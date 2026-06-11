# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.c`
- Purpose: top-level DPMAIF host-interface orchestration for T7xx data traffic, wiring hardware init/stop, PCIe IRQ registration, software ring allocation, PM entities, and modem-state-driven start/stop.
- Important symbols: `t7xx_dpmaif_hif_init()` allocates `struct dpmaif_ctrl`, registers PM entity and PCIe IRQs, and allocates RX/TX software resources; `t7xx_dpmaif_start()` populates `dpmaif_hw_params`, allocates initial BAT/frag buffers, initializes HW, sends initial BAT counts, and enables IRQs; `t7xx_dpmaif_md_state_callback()` maps modem states to start/stop actions.
- Dependencies/integration: depends on low-level DPMAIF helpers, separate RX/TX helper modules, T7xx PCIe interrupt tables, PM entity registration, and a callback vtable back into the netdev layer.
- Risks/study notes: start/stop is stateful (`DPMAIF_STATE_PWROFF/PWRON`); visible error paths free shared BAT tables directly after partial start failures, so ownership/refcount behavior with per-RX-queue references deserves careful tracing.
