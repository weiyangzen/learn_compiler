# Research: sources/bpf-next/include/uapi/linux/seg6_genl.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/seg6_genl.h`
- Purpose: generic-netlink family definition for SRv6 HMAC and tunnel source configuration.
- Important symbols/config: family name/version, attribute enum `SEG6_ATTR_*`, command enum `SEG6_CMD_*`.
- Dependencies/integration: userspace generic-netlink tools rely on these IDs to talk to the SEG6 family.
- Risks: bare enums only; type/length expectations live in kernel-side policy, so callers need matching implementation knowledge.
- Study notes: small control-plane header, separate from route attribute APIs.
