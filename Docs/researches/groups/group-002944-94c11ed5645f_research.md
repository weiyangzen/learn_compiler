## `sources/bpf-next/drivers/parport/parport_cs.c`
- Purpose: PCMCIA front-end that configures a card via the PCMCIA core, then hands the actual low-level port handling to `parport_pc_probe_port()`. The file is explicitly tuned for Quatech/related adapters rather than being a generic PCMCIA parport implementation.
- Important symbols/config: module param `epp_mode` controls whether `FORCE_EPP_MODE` is ORed into `config_index`; `parport_info_t` stores the `pcmcia_device`, registered `struct parport *`, and a simple `ndev` flag. `parport_config_check()` forces both I/O windows to 8-bit width before `pcmcia_request_io()`.
- Dependencies/integration: depends on the PCMCIA resource/config path (`pcmcia_loop_config`, `pcmcia_enable_device`, `pcmcia_disable_device`) and on the generic PC-style backend in `parport_pc.c`. After probing, it manually adds `PARPORT_MODE_PCSPP` and optionally `PARPORT_MODE_TRISTATE|PARPORT_MODE_EPP`.
- Risks/study notes: IRQ is mandatory here (`if (!link->irq) goto failed`), so non-IRQ cards are rejected. Failure cleanup is split across `parport_config()` and `parport_detach()`, with `parport_config()` freeing `link->priv` itself on failure; that ownership is subtle and worth checking against PCMCIA probe/remove semantics.

## `sources/bpf-next/drivers/parport/parport_gsc.c`
- Purpose: HP PA-RISC GSC/LASI parallel-port backend for integrated PC-style hardware, with its own register accessors and mode probing but using the generic parport core interfaces.
- Important symbols/config: `clear_epp_timeout()`, `parport_SPP_supported()`, and `parport_PS2_supported()` implement capability probing; `parport_gsc_ops` exposes the per-port operations. `parport_gsc_probe_port()` builds a temporary `struct parport`, probes, then calls `parport_register_port()` and installs the cloned ops/private state.
- Dependencies/integration: depends on `parport_gsc.h` inline accessors, PA-RISC device discovery (`struct parisc_driver`, `register_parisc_driver`), and generic helpers like `parport_ieee1284_*`, `parport_announce_port()`, and `parport_irq_handler`.
- Risks/study notes: mode detection only visibly enables `PARPORT_MODE_PCSPP` and optionally `PARPORT_MODE_TRISTATE`; EPP/ECP callbacks exist in the ops table, but no visible probe sets those mode bits. Resource lifetime is manual: IRQ, private data, and cloned ops are all explicitly freed in `parport_remove_chip()`.

## `sources/bpf-next/drivers/parport/parport_gsc.h`
- Purpose: header for the GSC driver defining register offsets, private per-port state, and the inline read/write/control helpers used both directly and through `parport_operations`.
- Important symbols/config: `EPPDATA/EPPADDR/CONTROL/STATUS/DATA` define register layout; `struct parport_gsc_private` caches control register state in `ctr` plus `ctr_writable`. `DELAY_TIME` optionally wraps `gsc_readb/gsc_writeb` with `udelay()`, but defaults to zero.
- Dependencies/integration: binds this backend to GSC bus accessors (`gsc_readb`, `gsc_writeb`) and the generic parport control-bit conventions (`PARPORT_CONTROL_*`). `parport_gsc_write_control()` / `parport_gsc_frob_control()` translate only the standard control bits and keep a software shadow.
- Risks/study notes: several helpers deliberately rely on the soft copy rather than hardware reads, so correctness depends on all writes going through these accessors. The debug warnings around bit `0x20` show an API constraint: callers are supposed to use `data_reverse()` / `data_forward()` instead of raw control writes for direction changes.

## `sources/bpf-next/drivers/parport/parport_ip32.c`
- Purpose: SGI IP32/O2 built-in parallel-port driver for a memory-mapped TL16PIR552-like controller, implementing SPP/PS2 plus hardware EPP and FIFO-backed SPP/ECP paths, with optional DMA.
- Important symbols/config: module params `features` and `verbose_probing` gate IRQ/DMA/SPP/EPP/ECP enablement. Key state lives in `struct parport_ip32_private` and global `parport_ip32_dma`; register semantics are encoded by `DSR_*`, `DCR_*`, `CNFGA/B_*`, and `ECR_*`. `parport_ip32_probe_port()` builds the port, probes ECR/FIFO support, requests IRQ/DMA, then replaces default IEEE1284 ops with hardware-specific ones when supported.
- Dependencies/integration: tied to SGI MACE/IP32 MMIO (`mace->isa.parallel`, `mace->isa.ecp1284`, MACE IRQ constants), generic parport core APIs, DMA mapping APIs, and IEEE1284 helpers. Register layout is derived by `parport_ip32_make_isa_registers()` using `regshift = 8`, matching the replicated register spacing on this hardware.
- Risks/study notes: ECP support is explicitly incomplete (`ecp_read_data` and `ecp_write_addr` are FIXME); DMA only supports `DMA_TO_DEVICE` and uses `BUG_ON(dir != DMA_TO_DEVICE)`. Several static globals (`this_port`, `parport_ip32_dma`, sticky warning flags) make the implementation intentionally single-port and stateful.

## `sources/bpf-next/drivers/parport/parport_mfc3.c`
- Purpose: Amiga Multiface 3 parallel-port backend built on an MC6821 PIA, translating Centronics signals to parport semantics and sharing one Amiga interrupt line across cards.
- Important symbols/config: `control_pc_to_mfc3()` / `control_mfc3_to_pc()` and `status_mfc3_to_pc()` perform the signal mapping; `mfc3_data_forward()` / `mfc3_data_reverse()` switch the PIA data-direction register by toggling `PIA_DDR`. `pp_mfc3_ops` exports the backend to the core.
- Dependencies/integration: depends on Zorro bus discovery (`zorro_find_device`), Amiga IRQs (`IRQ_AMIGA_PORTS`), PIA register layout from `<linux/mc6821.h>`, and generic parport registration/IRQ helpers.
- Risks/study notes: shared interrupt management is global via `use_cnt` and `this_port[]`; the ISR scans all possible cards and checks each board’s interrupt bit. `mfc3_save_state()` / `mfc3_restore_state()` manipulate `pddrb` in both data and status paths, which looks subtle enough to audit closely against the intended PIA A/B register usage.

## `sources/bpf-next/drivers/parport/parport_pc.c`
- Purpose: main PC-style parallel-port implementation and probe engine, covering ISA, PnP, PCI, platform-created pseudo-devices, Super-I/O discovery, EPP/ECP/FIFO/DMA mode detection, and exported `parport_pc_probe_port()` / `parport_pc_unregister_port()`.
- Important symbols/config: low-level mode helpers `frob_econtrol()`, `change_mode()`, `clear_epp_timeout()`; probing helpers such as `parport_SPP_supported()`, `parport_ECR_present()`, `parport_EPP_supported()`, `parport_ECP_supported()`, `parport_irq_probe()`, and `parport_dma_probe()`. `__parport_pc_probe_port()` is the core constructor, while large `cards[]` and PCI/PnP ID tables encode board-specific BAR layouts and ECR quirks.
- Dependencies/integration: deep integration with the parport core, ISA DMA, PCI, PnP, platform bus, and arch hooks (`parport_pc_find_nonpci_ports`). Other drivers in this subset reuse it directly, notably `parport_cs.c` and `parport_serial.c`.
- Risks/study notes: this code heavily pokes live hardware to infer capabilities, so many paths are heuristic and device-specific. Conditional compilation materially changes behavior (`CONFIG_PARPORT_1284`, `CONFIG_PARPORT_PC_FIFO`, `CONFIG_PCI`, `CONFIG_PNP`, `CONFIG_ISA_DMA_API`), so studying any runtime path requires tracking config guards.

## `sources/bpf-next/drivers/parport/parport_serial.c`
- Purpose: PCI multi-I/O combiner for cards that expose both serial and parallel functions from one PCI function, registering parport ports through `parport_pc_probe_port()` and serial ports through `8250_pci`.
- Important symbols/config: `cards[]` describes parallel BAR geometry; `pci_parport_serial_boards[]` describes serial geometry for `pciserial_init_ports()`. `netmos_parallel_init()` mutates `numports` based on device/subsystem IDs for NetMos boards.
- Dependencies/integration: depends on `parport_pc` as the parallel backend and `8250_pci` as the serial backend. `parport_serial_pci_probe()` enables the device, registers parport ports first, then serial ports, and stores both under one `parport_serial_private`.
- Risks/study notes: suspend/resume only forwards power-management callbacks to the serial side and leaves a `FIXME` for parport state. IRQ handling assumes vector 0 from `pci_irq_vector(dev, 0)` is the right shared interrupt for all parallel ports on the board.

## `sources/bpf-next/drivers/parport/parport_sunbpp.c`
- Purpose: SPARC SBUS/SBUS-OF driver for the Sun bidirectional parallel port (`SUNW,bpp`), mapping native BPP/DMA/handshake registers into PC-style parport operations.
- Important symbols/config: `status_sunbpp_to_pc()` and `control_sunbpp_to_pc()` translate SBUS register bits to `PARPORT_STATUS_*` and `PARPORT_CONTROL_*`; `parport_sunbpp_frob_control()` writes `p_tcr` and `p_or` to emulate PC control semantics. `bpp_probe()` ioremaps the OF resource, clones the ops table, registers the port, and requests the shared IRQ.
- Dependencies/integration: uses Open Firmware / platform-device discovery, SBUS accessors (`sbus_readb/writel`), Sun BPP register definitions from `<asm/sunbpp.h>`, and the generic parport/IRQ APIs.
- Risks/study notes: despite comments about DMA hardware, the visible driver registers the port with `PARPORT_DMA_NONE` and only toggles the DMA interrupt-enable bit. Resource ownership is manual: mapped MMIO, cloned ops, IRQ, and parport all unwind in `bpp_remove()`.

## `sources/bpf-next/drivers/parport/probe.c`
- Purpose: IEEE 1284 device-ID probing and parsing layer, turning raw device ID strings into `parport_device_info` fields and kernel log output.
- Important symbols/config: `classes[]` maps class tokens to descriptions; `parse_data()` tokenizes semicolon-separated `KEY:VALUE` pairs, normalizes keys, fills `mfr/model/class/cmdset/description`, and infers printer class from `PJL`/`PCL`. `parport_read_device_id()` implements the low-level length-handling heuristics, while `parport_device_id()` performs open/claim/negotiate/read/release.
- Dependencies/integration: depends on generic parport operations such as `parport_open`, `parport_claim_or_block`, `parport_negotiate`, and `parport_read`. Parsed data lands in `port->probe_info[device + 1]`, which matches the procfs autoprobe reporting in `procfs.c`.
- Risks/study notes: the read path explicitly handles multiple broken-device conventions for ID length (big-endian, little-endian, off-by-two, endless nibble streams). The parser mutates and frees previously stored strings, so repeated probe runs update state rather than append to it.

## `sources/bpf-next/drivers/parport/procfs.c`
- Purpose: sysctl/proc exposure for parport runtime state and defaults, including per-port hardware metadata, active-device reporting, autoprobe strings, and per-device timeslice tuning.
- Important symbols/config: read handlers `do_active_device()`, `do_autoprobe()`, `do_hardware_*()` back the sysctl entries. Templates `parport_sysctl_template`, `parport_device_sysctl_template`, and `parport_default_sysctl_table` define the exported nodes under `dev/parport/...`.
- Dependencies/integration: depends on both `CONFIG_SYSCTL` and `CONFIG_PROC_FS`; otherwise stubbed registration functions become no-ops. It also initializes and tears down the parport bus wrapper via `parport_bus_init()` / `parport_bus_exit()`, so this file is part of user-visible registration, not just diagnostics.
- Risks/study notes: this is legacy sysctl-style proc plumbing with fixed-size local buffers and single-read `ppos` semantics. `do_autoprobe()` reports the parsed `probe_info` populated by `probe.c`, so those two files form one visible device-identification path.
