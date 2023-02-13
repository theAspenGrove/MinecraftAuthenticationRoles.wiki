You'll need to get your API key from MinecraftAuth by visiting [this link](https://minecraftauth.me/api/token) and copying the text it displays to the configuration file under the `API-token` entry.  
`API-token: ""`  
   
After you've adding your API key, you can start adding role sections. Each section provided under `roles-to-sync` will be evaluated for every player and if the player passes the conditions outlined in `<role>.conditions` they'll be granted every permission in `<role>.permissions`. If the user *doesn't* match the conditions then all of the permissions in `<role>.permissions` will be removed from the user. The conditions are evaluated as an or statement by default, but if you use only one entry and use the word ` and ` between subsequent conditions on the same entry then it will be evaluated as an and statement in the order the conditions are entered. See the two examples below.  
  
  
## Examples
This `FollowerOfAll` rank requires that the user be both a YouTube Subscriber *and* and Twitch Follower.
```
FollowerOfAll:
    conditions:
      - YouTubeSubscriber() and TwitchFollower()
    permissions:
      - group.FollowerOfAll
```
   
This `Supporter` rank required that the user be either a Twitch Subscriber, a Patreon Member, a YouTube Member, or a Glimpse Sponsor.
```
Supporter:
    conditions:
      - TwitchSubscriber()
      - PatreonMember()
      - YouTubeMember()
      - GlimpseSponsor()
    permissions:
      - group.supporter
```
## Supported Conditions
The following conditions are currently supported, the idea being to support all conditions supported by MinecraftAuth. These are all of the conditions they support as of writing and release of 1.0.  
  
Each condition requires that the user also have that service linked on https://minecraftauth.me/.  
  
- Has specified Discord role? `DiscordRole(000000000000000000)`
  - [(requires the MinecraftAuth Discord bot present in server.)](https://scarsz.me/authorize#431633201711022091)
- Is in specified Discord server? `DiscordServer(000000000000000000)`
  - [(requires the MinecraftAuth Discord bot present in server.)](https://scarsz.me/authorize#431633201711022091)
- Is following you on Twitch? `TwitchFollower()`
- Is subscribed to you on Twitch? `TwitchSubscriber()`
- Is a tier 2 subscriber to you on Twitch? `TwitchSubscriber(2)`
  - takes `1`,`2`, or `3` representing tier levels.
- Is a YouTube subscriber? `YouTubeSubscriber()`
- Is a YouTube channel member (paid subscription)? `YouTubeMember()`
- Is a member of your Patreon campaign? `PatreonMember()`
- Is a member of your Patreon campaign at level "Diamond"? `PatreonMember("Diamond")`
  - Takes the name of the Patreon Tier
- Is sponsoring you on Glimpse? `GlimpseSponsor()`
- Is sponsoring you on Glimpse with the "minecraft" tier? `GlimpseSponsor("minecraft")`
  - Takes the name of the Glimpse Tier.