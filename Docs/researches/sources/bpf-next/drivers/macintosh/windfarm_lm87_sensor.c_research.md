# Research: sources/bpf-next/drivers/macintosh/windfarm_lm87_sensor.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_lm87_sensor.c`
- Purpose: exposes only the LM87 internal temperature channel relevant to Windfarm.
- Key symbols: `wf_lm87_read_reg()` with retry logic, `wf_lm87_get()`, probe-time scan of child nodes for `"int-temp"` and location substrings `"DIMM"` or `"Processors"`.
- Dependencies/integration: I2C raw send/recv, OF child-node inspection, and Windfarm registration. Module init is gated to `RackMac3,1`.
- Risks: most LM87 functionality is intentionally ignored; only one internal temp path is surfaced. Naming depends on OF child structure rather than the parent device alone. Unsupported layouts return `-ENODEV` and the control loops must tolerate missing sensors.
