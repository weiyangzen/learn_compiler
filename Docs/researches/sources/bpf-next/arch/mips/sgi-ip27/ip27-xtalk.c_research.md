# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-xtalk.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-xtalk.c`
- Purpose: generic Crosstalk/XBow discovery for IP27 and bridge/w1 platform-device creation.
- Key symbols: `bridge_platform_create()`, `probe_one_port()`, `xbow_probe()`, `xtalk_probe_node()`, `xtalk_init()`.
- Dependencies/integration: reads Xtalk widget IDs from node SWIN windows, uses KL config to arbitrate XBow master ownership, and registers `"sgi_w1"` plus `"xtalk-bridge"` platform devices with resource/platform-data payloads.
- Risks/study notes: only Bridge/XBridge widgets get first-class handling; other widgets are just logged as unknown. Resource/address computation is heavily tied to NASID and SWIN layout macros.
