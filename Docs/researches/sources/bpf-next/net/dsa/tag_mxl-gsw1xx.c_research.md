# Research: sources/bpf-next/net/dsa/tag_mxl-gsw1xx.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_mxl-gsw1xx.c`
Purpose: MaxLinear GSW1xx special-tag driver using an 8-byte in-frame header.

Important symbols/configuration: tag ethertype is `ETH_P_MXLGSW`; TX word 1 carries enabled port map plus learning-disable; RX validates ethertype and reads source port from `GSW1XX_RX_PORT_MAP` in word 1.

Dependencies/integration: relies on DSA etype-header insertion/removal and `dsa_conduit_find_user()`. Registered as `DSA_TAG_PROTO_MXL_GSW1XX`.

Risks: RX variable named “port map” is treated as a single port identifier here, so the hardware contract must guarantee only one source bit/value; failure paths log ratelimited tag dumps, which is helpful but still indicates strict validation.

Study notes: simple modern vendor tagger with explicit diagnostics.
