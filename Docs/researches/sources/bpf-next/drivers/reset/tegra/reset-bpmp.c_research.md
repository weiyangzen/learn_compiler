# Research: sources/bpf-next/drivers/reset/tegra/reset-bpmp.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/tegra/reset-bpmp.c`
- Purpose: reset-controller front-end layered onto the Tegra BPMP mailbox protocol.
- Key symbols: `tegra_bpmp_reset_common()` formats `MRQ_RESET` requests with command + reset ID, sends them via `tegra_bpmp_transfer()`, and maps BPMP nonzero `rx.ret` to `-EINVAL`; `tegra_bpmp_init_resets()` installs ops into the existing `struct tegra_bpmp`.
- Dependencies/integration: tightly integrated with BPMP core structs/ABI; no probe function because BPMP core calls `tegra_bpmp_init_resets()`.
- Risks/study notes: no status op; only reset/assert/deassert are supported, and transport/message layout must stay ABI-compatible with BPMP firmware.
