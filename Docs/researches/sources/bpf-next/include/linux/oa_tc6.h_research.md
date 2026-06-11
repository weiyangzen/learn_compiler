# Research: sources/bpf-next/include/linux/oa_tc6.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/oa_tc6.h`
- Purpose: public API for the OPEN Alliance TC6 10BASE-T1x MAC-PHY serial interface framework over SPI.
- Important symbols/config: opaque `struct oa_tc6`, lifecycle APIs `oa_tc6_init/exit`, register read/write single and multi helpers, TX path `oa_tc6_start_xmit()`, and `oa_tc6_zero_align_receive_frame_enable()`.
- Dependencies/integration: depends on Ethernet core, SPI, and `net_device`; intended as a reusable lower layer for MAC-PHY drivers using the OA TC6 serial protocol.
- Risks/study notes: no locking/context documentation is present here; transport framing and register-address semantics must be learned from implementation/spec.
