# Research: sources/bpf-next/include/linux/platform_data/serial-sccnxp.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/serial-sccnxp.h`
Purpose: platform data and line-mapping macros for NXP SCCNXP UARTs. Key symbols: line/signal constants, `MCTRL_SIG(sig, line)`, detailed example, and `struct sccnxp_pdata { reg_shift, mctrl_cfg[], poll_time_us }`. Integration role is defining modem-control signal routing and register spacing for a board. Risks/study: signal-to-line mappings are encoded by shifting into one `u32`; verify width assumptions.
