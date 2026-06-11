# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman.c

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman.c`
Core FMan platform driver and hardware bring-up for Freescale/NXP DPAA Frame Manager. It owns SoC discovery from DT, MMIO register block layout, MURAM-backed resource allocation, exception/IRQ dispatch, per-port resource accounting, and exported control/query APIs for MAC/port subdrivers.

Important symbols/configuration:
- Large register/bitfield map for DMA, FPM, BMI, QMI, HWP, IRAM, interrupt enables, and default thresholds.
- Runtime state is split between `struct fman_state_struct` (detected SoC limits, accumulated allocations, exception bitmap, QMan channel info) and `struct fman_cfg` (pre-init configuration staged until `fman_init()` completes).
- Register overlay structs: `fman_fpm_regs`, `fman_bmi_regs`, `fman_qmi_regs`, `fman_dma_regs`, `fman_hwp_regs`, `fman_iram_regs`.
- Exported APIs used by other FMan pieces: `fman_register_intr()`, `fman_set_port_params()`, `fman_reset_mac()`, `fman_set_mac_max_frame()`, `fman_get_revision()`, `fman_get_qman_channel_id()`, `fman_get_max_frm()`, `fman_get_rx_extra_headroom()`, `fman_bind()`.

Dependencies/integration:
- Depends on `fman_muram` for internal RAM allocation and `fman_keygen` for KeyGen init.
- MAC drivers register normal/error callbacks through `fman_register_intr`; `fman_irq()` and `fman_err_irq()` fan-in FMan and MAC interrupts.
- DT parsing in `read_dts_node()` supplies base address, IRQs, clock, QMan channel range, and MURAM resource; `fman_probe()` sequences `fman_config()` then `fman_init()`.

Risks / code notes:
- `is_init_done()` is intentionally inverted: it returns `true` when `cfg == NULL`, meaning initialization is already finished. The name is easy to misuse.
- `fman_init()` clears `state->exceptions` with enum values `FMAN_EX_*` instead of exception bitmasks `EX_*` in two places; that looks like a real bitmask bug.
- `free_init_resources()` frees FIFO memory using `fman->fifo_size`, but `fifo_size` is never set in this file after allocation; cleanup looks incomplete for FIFO.
- `fman_muram_init()`, `keygen_init()`, and allocated state/config have no visible remove-path teardown because the platform driver has no `.remove`.
- Error/erratum handling is SoC-revision-specific and very stateful (`fill_soc_specific_params()`, `fman_reset()`), so revision mismatches are high-risk.

Study notes:
- Read in order: `fman_config()` -> `fill_soc_specific_params()` -> `fman_init()` -> `dma_init()/fpm_init()/bmi_init()/qmi_init()` -> IRQ handlers.
- Port resource accounting lives in `set_size_of_fifo()`, `set_num_of_tasks()`, and `set_num_of_open_dmas()`; those are the key admission-control points for port drivers.
- Boot/module params only cover RX headroom and global max frame length; most hardware tuning is hard-coded or revision-derived.
