## `sources/bpf-next/drivers/scsi/aha152x.c`
Purpose: full Linux SCSI host driver for AHA-152x/AIC-6260 ISA-class adapters, including probe/autoconfig, queueing, bus-phase state machine, interrupt handling, error recovery, and procfs diagnostics.

Important symbols/configuration: `struct aha152x_hostdata` holds live bus/queue/state; `struct aha152x_cmd_priv` is per-command private state via `cmd_size`; `states[]` drives the phase engine (`seldo/msgi/datai/...`); module params and `struct aha152x_setup` control I/O, IRQ, SCSI ID, reconnect, parity, sync, delay, and geometry translation.

Dependencies: Linux SCSI midlayer (`scsi_host_template`, EH hooks, SG helpers, SPI transport helpers), ISA/PNP resource APIs, raw port I/O macros from `aha152x.h`, and workqueue/locking primitives.

Integration role: registers one or two legacy hosts, verifies IRQ by a software interrupt, then bridges low-level chip phases to midlayer completions via `queuecommand`, `scsi_done`, `bios_param`, and reset handlers; also supports PCMCIA/ISAPnP build variants through preprocessor paths.

Risks: the driver is heavily timing- and register-order-dependent, uses busy waits and direct FIFO draining/filling, and contains fail-hard paths (`aha152x_error()` panics). A notably suspicious visible bug is `if (syncneg)` in `msgi_run()` inside SDTR handling: `syncneg` is an enum constant, so that branch is always true. Debug/proc paths also assume internal scratch state is valid.

Study notes: start with `aha152x_probe_one()`, `aha152x_internal_queue()`, `intr()`, `is_complete()`, then the per-phase handlers (`busfree_run`, `seldo_run`, `msgi_run`, `datai_run`, `datao_run`). The command lifecycle is queue list -> `CURRENT_SC` -> `DONE_SC`/disconnect list -> completion or sense retry.

## `sources/bpf-next/drivers/scsi/aha152x.h`
Purpose: hardware-facing register map and driver ABI for the AHA-152x family.

Important symbols/configuration: register offsets (`SCSISEQ`, `SSTAT*`, `DMACNTRL*`, `DATAPORT`), bit definitions for bus phases and interrupts, transfer-count helpers (`GETSTCNT`, `SETSTCNT`), port access macros (`SETPORT`, `GETPORT`, `TESTHI/TESTLO`), `aha152x_config` board EEPROM/port config view, and `struct aha152x_setup` used by probe paths.

Dependencies: assumes x86-style byte port I/O (`inb/outb`) and host-local `HOSTIOPORT0/HOSTIOPORT1` macros provided by the C file.

Integration role: this header is the chip contract for `aha152x.c`; nearly all runtime state transitions and interrupt programming use these symbolic register names and bit masks.

Risks: macro-heavy register access makes control flow hard to audit; union bitfields in `aha152x_config` are compiler/layout-sensitive; some macros reference fields not visible in the current hostdata definition (`TC1550`), suggesting legacy drift.

Study notes: map the register groups first: SCSI core signals/status, DMA/FIFO control, then configuration bits from `PORTA/PORTB`. The helper macros explain most of the low-level code in `aha152x.c`.

## `sources/bpf-next/drivers/scsi/aha1542.c`
Purpose: Linux SCSI driver for AHA-1542-compatible adapters using mailbox/CCB firmware commands instead of a hand-written bus-phase engine.

Important symbols/configuration: `struct aha1542_hostdata` owns mailbox rings, CCB array, and active command slots; `struct aha1542_cmd` is a per-command coherent bounce buffer; module params tune ISA/PNP probing plus bus on/off time and DMA speed; `aha1542_queuecommand()`, `aha1542_interrupt()`, and reset handlers form the runtime core.

Dependencies: ISA I/O ports and DMA APIs, PnP/ISA driver frameworks, coherent DMA for mailboxes/CCBs/bounce buffers, SCSI midlayer callbacks, and register/CCB definitions from `aha1542.h`.

Integration role: probe discovers board config from firmware, allocates coherent mailbox/CCB memory, requests IRQ/DMA channel, then submits SCSI commands by filling a CCB and poking `CMD_START_SCSI`; completions arrive through mailbox-in interrupts and are translated to `cmd->result`.

Risks: error handling is legacy and sometimes panics (`panic("Unable to find empty mailbox...")`). Direction bits are inferred only from READ/WRITE 6/10 opcodes, not generic `sc_data_direction`, which is fragile for other data commands. `aha1542_free_cmd()` calls `scsi_dma_unmap()` even though this file visibly uses a preallocated coherent bounce buffer rather than a matched `scsi_dma_map()` path. PnP probe logic also risks an out-of-range `indx` if all `io[]` slots are already filled.

Study notes: read `aha1542_hw_init()` first, then `setup_mailboxes()`, `aha1542_queuecommand()`, and `aha1542_interrupt()`. The driver is much more firmware-queue-centric than `aha152x`.

## `sources/bpf-next/drivers/scsi/aha1542.h`
Purpose: low-level register, mailbox, and CCB definitions for AHA-1542 firmware protocol.

Important symbols/configuration: status/control/data port macros, command opcodes (`CMD_MBINIT`, `CMD_START_SCSI`, `CMD_RETCONF`, `CMD_EXTBIOS`), `struct mailbox`, `struct ccb`, and compact address conversion helpers (`any2scsi`, `scsi2int`, `xscsi2int`).

Dependencies: Linux integer types and `BIT()` semantics from included headers.

Integration role: defines the hardware/firmware ABI consumed directly by `aha1542.c` when programming mailbox commands, decoding interrupts, and formatting CCBs.

Risks: 24-bit pointer encoding (`ccbptr`, `dataptr`) and fixed-size CDB/sense storage are ABI-critical and easy to misuse; the CCB layout assumes old adapter firmware semantics.

Study notes: the most important mental model is “mailbox points to CCB; CCB embeds command, data pointer, status, and auto-sense area.” The header is compact but nearly every field is live protocol.

## `sources/bpf-next/drivers/scsi/aha1740.c`
Purpose: EISA enhanced-mode driver for AHA-1740-class controllers using ECBs and mailbox-style attention registers.

Important symbols/configuration: `struct aha1740_hostdata` stores EISA device context, translation mode, ECB pool, and DMA base; `struct aha1740_sg` wraps a DMA-coherent scatter/gather table; `aha1740_queuecommand_lck()`, `aha1740_intr_handle()`, and `aha1740_probe()` are the main execution path.

Dependencies: EISA bus framework, DMA mapping/coherent allocation, SCSI midlayer, raw I/O port access, and chip structures/macros from `aha1740.h`.

Integration role: enhanced-mode EISA probe allocates a `Scsi_Host`, DMA-maps the ECB array, requests IRQ, and submits ECB addresses through mailbox-out/attention registers; interrupt completion decodes adapter status and returns commands to the SCSI core.

Risks: several paths still panic on hardware/queue failures. `aha1740_queuecommand_lck()` reserves an ECB before allocating `host_scribble`; on allocation failure it returns without releasing that ECB slot. `aha1740_biosparam()` tests `ip[2]` before visibly initializing it and truncates `sector_t` into `int size`. The `DEBUG` block references `bufflen` without a visible declaration, indicating stale debug code.

Study notes: follow `aha1740_probe()` -> `aha1740_getconfig()` -> `aha1740_queuecommand_lck()` -> `aha1740_intr_handle()`. Compared with `aha1542`, the ECB path is more DMA-structured and EISA-specific.

## `sources/bpf-next/drivers/scsi/aha1740.h`
Purpose: register map and ECB/scatter-gather ABI for AHA-1740 enhanced mode.

Important symbols/configuration: EISA slot/control register offsets, mailbox and interrupt status registers (`G2INTST`, `G2STAT`, `MBOXOUT*`, `ATTN`), `struct aha1740_chain`, and `struct ecb` with hardware-defined fields followed by driver-private extensions (`SCpnt`, `done`).

Dependencies: Linux types plus platform code that performs actual I/O and DMA.

Integration role: this is the device contract used by `aha1740.c` for probing enhanced mode, building ECBs, translating DMA addresses, and decoding completion state.

Risks: `struct ecb` uses C bitfields in a hardware-facing structure, so layout assumptions matter. The split between hardware-defined and driver-defined tail fields is critical to keep intact.

Study notes: focus on `struct ecb`; the comments mark exactly where hardware ownership ends. The `ATTN_*` and `G2INTST_*` constants explain almost all command submission/completion flow.

## `sources/bpf-next/drivers/scsi/aic7xxx/Makefile`
Purpose: kbuild orchestration for the `aic7xxx`/`aic79xx` driver family, including generated firmware/register artifacts.

Important symbols/configuration: `obj-$(CONFIG_SCSI_AIC7XXX)` and `obj-$(CONFIG_SCSI_AIC79XX)` assemble family-specific objects; conditional additions gate EISA/PCI support and “pretty print” register decoders; `clean-files` names generated headers/C files; `WARNINGS_BECOME_ERRORS` adds `-Werror`.

Dependencies: generated files from `aicasm`, source `.seq`/`.reg` inputs, and shipped fallback register-printer C files when firmware generation is disabled.

Integration role: this file is the build-time switchboard joining core logic, OS glue, bus front-ends, and generated sequencer/register sources. It also explicitly wires object dependencies on generated headers.

Risks: build correctness depends on config combinations; generated headers are mandatory for many objects, so stale or missing `aicasm` output can break the family. The split between generated and shipped sources is easy to overlook.

Study notes: the most relevant flow is `.seq/.reg` -> `aicasm` -> `*_seq.h`/`*_reg.h`/optional `*_reg_print.c` -> compiled driver objects.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7770.c`
Purpose: product-specific configuration for AIC-7770/AHA-274x/AHA-284x controllers within the broader `aic7xxx` core.

Important symbols/configuration: `aic7770_ident_table[]` maps IDs to setup routines; `aic7770_config()` performs device-type setup, register mapping, chip reset/init, IRQ validation, EEPROM/BIOS parsing, transfer defaults, FIFO/bus timing setup, generic `ahc_init()`, and interrupt mapping; `aha2840_load_seeprom()` imports per-target and adapter settings.

Dependencies: shared `aic7xxx` core APIs (`ahc_softc_init`, `ahc_reset`, `ahc_init`, `ahc_intr_enable`, `ahc_read_seeprom`), register definitions from included headers, and bus-specific mapping/IRQ helpers supplied elsewhere.

Integration role: this is the controller-family “bring-up” layer between the generic `aic7xxx` core and Linux/EISA/VL front-ends. It decides chip flags/features/bugs, populates persistent configuration, and leaves a ready `ahc_softc`.

Risks: setup is register-order sensitive and assumes legacy BIOS/SEEPROM formats. Visible magic like `ahc->flags |= 1` for “primary channel” tracking is opaque. Falling back from missing SEEPROM to defaults changes behavior materially.

Study notes: `aic7770_config()` is the hub; then inspect `ahc_aic7770_*_setup()` and `aha2840_load_seeprom()` to see where board identity turns into feature flags and target settings.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7770_osm.c`
Purpose: Linux OS-specific attachment glue for `aic7770`-class EISA controllers.

Important symbols/configuration: `aic7770_map_registers()` reserves I/O space; `aic7770_map_int()` requests IRQ and records it in platform data; `aic7770_probe()` allocates an `ahc_softc`, calls `aic7770_config()`, and registers the SCSI host; `aic7770_driver` exposes the EISA match table.

Dependencies: Linux device/EISA APIs plus the shared `aic7xxx` Linux/core layers (`ahc_alloc`, `ahc_linux_register_host`, `ahc_free`, `ahc_linux_isr`).

Integration role: this file is the bridge from Linux EISA enumeration to the common `aic7xxx` controller core. It does not implement SCSI logic; it wires platform resources and lifecycle.

Risks: cleanup relies heavily on core helpers (`ahc_free`) to release resources acquired here. There is also a visible small leak risk if `kstrdup()` succeeds and `ahc_alloc()` fails before ownership of `name` is transferred.

Study notes: read this after `aic7770.c`; it is thin glue, and its main value is showing how the shared `ahc_softc` is instantiated on Linux.

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx.h`
Purpose: large shared core header for the `aic79xx` family, defining hardware-facing SCB layout, controller state, feature/bug flags, negotiation state, EEPROM/VPD formats, and OS-neutral driver interfaces.

Important symbols/configuration: chip/feature/bug enums (`ahd_chip`, `ahd_feature`, `ahd_bug`, `ahd_flag`); ABI-critical `struct hardware_scb`; software `struct scb`/`struct scb_data`; target-mode state types; negotiation structures (`ahd_transinfo`, `ahd_initiator_tinfo`); `struct seeprom_config`/`struct vpd_config`; top-level `struct ahd_softc`.

Dependencies: generated register definitions from `aic79xx_reg.h`, busdma and BSD-style queue/list macros, platform-specific forward declarations, and optional target-mode build gates.

Integration role: this header is the contract between sequencer firmware, generic core logic, and OS-specific front-ends. Its field layouts, constants, and helper macros determine memory shared with hardware and most controller policy state.

Risks: many structures are ABI-sensitive to firmware/hardware layout, especially `hardware_scb`, SG segment encoding, and EEPROM formats. Numerous bit-packed flags and reused fields mean small changes can break both runtime behavior and on-card DMA protocols.

Study notes: start with `struct hardware_scb`, then `struct scb`, then `struct ahd_softc`. The comments around residual SG handling are especially valuable because they explain how sequencer-visible state is interpreted on completion.
