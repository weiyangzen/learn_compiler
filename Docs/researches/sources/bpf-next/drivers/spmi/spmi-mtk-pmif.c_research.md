# Research: sources/bpf-next/drivers/spmi/spmi-mtk-pmif.c

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spmi/spmi-mtk-pmif.c`
Purpose: MediaTek PMIF/SPMI controller driver. It handles PMIF software-interface transactions, optional SPMI command arbitration, SoC-specific register maps, clocks, and SPMI-resident interrupt routing for newer hardware.

Important symbols/configuration:
- Per-SoC register maps: `mt6873_regs`, `mt8195_regs`, `mt6873_spmi_regs`, `mt8195_spmi_regs`, described by `struct pmif_data`.
- Runtime state: `struct pmif`, `struct pmif_bus`, `struct ch_reg`.
- Transfer ops: `pmif_arb_cmd()`, `pmif_spmi_read_cmd()`, `pmif_spmi_write_cmd()`.
- IRQ support: `mtk_spmi_handle_chained_irq()`, `mtk_spmi_rcs_irq_*`, `mtk_spmi_irq_init()`.
- Probe/remove: `mtk_spmi_bus_probe()`, `mtk_spmi_probe()`, `mtk_spmi_remove()`.

Dependencies:
- OF-only platform binding, multiple named register regions (`pmif`, `spmimst`), clock bulk APIs, chained IRQ support, IRQ domains, SPMI framework.
- `spmi_ver` and `num_spmi_buses` in `pmif_data` gate interrupt support and multi-bus topology.

Integration role:
- This is the most feature-rich backend in the subset: it instantiates one or more `spmi_controller`s from a PMIF block and exposes per-slave interrupt fanout through an IRQ domain.

Risks:
- Multi-bus probing is complex: controller objects are per child node on newer SoCs, but shared PMIF channel metadata (`arb->chan`) is set once afterward.
- Read/write transfers are limited to 4 bytes and rely on FSM polling under raw spinlock; timeouts can leave the channel needing explicit `VLD_CLR`.
- IRQ translation intentionally ignores `intspec[1]`; downstream drivers must read the PMIC’s own interrupt status to disambiguate sub-IRQs.
- Manual clock get/put and non-devm `spmi_controller_add/remove` require careful remove-path symmetry.

Study notes:
- The file has two layers: PMIF data path and optional SPMI interrupt-controller path.
- `pmif_data` is the key abstraction for comparing SoC variants; `mt8196` adds `spmi_ver = 2` and `num_spmi_buses = 2`, which is what activates the newer IRQ/multi-bus behavior.
