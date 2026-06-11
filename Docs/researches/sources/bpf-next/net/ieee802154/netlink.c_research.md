# Research: sources/bpf-next/net/ieee802154/netlink.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/netlink.c`
Registers the legacy `nl802154_family` generic-netlink family and provides helper constructors for request/reply/multicast messages. Key symbols are `ieee802154_nl_create()`, `ieee802154_nl_mcast()`, `ieee802154_nl_new_reply()`, `ieee802154_nl_reply()`, and the `ieee802154_ops` table binding legacy commands to handlers. Dependencies are the policy exported from `nl_policy.c` and handler implementations in `nl-mac.c`/`nl-phy.c`. Risk/study note: message sequencing uses a global spinlock-protected counter; most actual validation lives in handler code.
