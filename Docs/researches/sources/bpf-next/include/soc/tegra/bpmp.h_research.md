# Research: sources/bpf-next/include/soc/tegra/bpmp.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/bpmp.h`
This header is the Linux-side BPMP transport/control interface layered on top of the ABI header. Key types are `struct tegra_bpmp_soc` for SoC channel layout and ops, `struct tegra_bpmp_mb_data` for mailbox frame layout, `struct tegra_bpmp_channel`, the async MRQ registration types (`tegra_bpmp_mrq_handler_t`, `struct tegra_bpmp_mrq`), the main controller object `struct tegra_bpmp`, and `struct tegra_bpmp_message` for transfers. Dependencies include mailbox, reset/genpd, `iosys_map`, Tegra IVC, and `bpmp-abi.h`; integration-wise this is the public entry point other Tegra drivers use to send MRQs, register inbound handlers, and initialize BPMP-backed clocks/resets/powergates/debugfs. Risks/study notes: pay attention to the split between atomic vs threaded channels, fallback stubs when `CONFIG_TEGRA_BPMP` is off, the packed mailbox payload capped by `MSG_DATA_MIN_SZ`, and the fact that message/reset semantics are partly encoded in flags like `TEGRA_BPMP_MESSAGE_RESET`.
