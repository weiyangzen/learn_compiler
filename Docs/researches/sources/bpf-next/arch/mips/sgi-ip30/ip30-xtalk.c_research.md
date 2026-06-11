# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-xtalk.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-xtalk.c`
- Purpose: basic Crosstalk/XBow scanning for IP30 and bridge/w1 platform-device registration.
- Key symbols: `bridge_platform_create()`, `xbow_widget_active()`, `xtalk_init_widget()`, `ip30_xtalk_init()`.
- Dependencies/integration: walks widget IDs in reverse so BaseIO is probed first, checks XBow link-alive bits, reads widget IDs through SWIN windows, and emits `"sgi_w1"` / `"xtalk-bridge"` platform devices.
- Risks/study notes: only Bridge/XBridge widgets are recognized. The reverse probe order is an intentional policy to stabilize device enumeration (`eth0` ordering).
