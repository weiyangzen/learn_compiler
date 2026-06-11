# Research: sources/bpf-next/drivers/hsi/controllers/omap_ssi_core.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi_core.c`
- Purpose: top-level OMAP SSI controller driver. It registers the HSI controller, maps SYS/GDD blocks, manages global DMA/GDD interrupt handling, runtime PM, debugfs, and child port creation from DT.
- Important symbols: `ssi_gdd_complete()` finalizes DMA transfers; `ssi_gdd_tasklet()` drains GDD IRQ status; `ssi_clk_event()` reacts to clock-rate changes by idling ports, updating divisors, and re-enabling wake IRQs; `ssi_probe()` creates the HSI controller and then instantiates `ti,omap3-ssi-port` children.
- Dependencies/integration: depends on the HSI core (`hsi_alloc_controller`, `hsi_register_controller`), platform/DT APIs, common clock notifier APIs, runtime PM, and the per-port driver exported as `ssi_port_pdriver`. The exported `ssi_waketest()` hook is consumed by the McSAAB client.
- Risks: clock notifier path disables per-port wake IRQs and forces pinctrl idle/default transitions, so timing/ordering bugs could stall active traffic; `clk_notifier_register()` return value is ignored; tasklet/IRQ path assumes runtime PM state is valid and only logs if not. The wake-test path is explicitly marked as temporary hack.
- Study notes: read `ssi_add_controller()` for resource lifetime, `ssi_hw_init()` for initial register programming, and `ssi_remove_ports()` for DT child teardown behavior.
