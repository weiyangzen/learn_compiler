## `sources/bpf-next/drivers/media/pci/b2c2/flexcop-dma.c`
- Purpose: low-level DMA buffer lifecycle and register programming for FlexCop PCI DVB devices; allocates one coherent region and splits it into two half-buffers for ping-pong DMA.
- Important symbols: `flexcop_dma_allocate`, `flexcop_dma_free`, `flexcop_dma_config`, `flexcop_dma_xfer_control`, `flexcop_dma_control_timer_irq`, `flexcop_dma_config_timer`; DMA register fields are written through `flexcop_ibi_value` unions and `fc->read_ibi_reg`/`write_ibi_reg`.
- Dependencies: PCI DMA API (`dma_alloc_coherent`, `dma_free_coherent`), FlexCop register enums like `dma1_000`, `dma2_010`, and bit selectors `FC_DMA_1`, `FC_DMA_SUBADDR_0/1`.
- Integration role: this is the reusable DMA helper layer consumed by the PCI bus driver; `flexcop-pci.c` uses it to allocate both DMA channels, program SRAM destinations, start/stop transfers, and enable timer IRQ-driven streaming.
- Risks: allocation requires an even total `size`, then internally halves it; register programming shifts DMA addresses by 2 and stores size in 32-bit words, so caller assumptions about alignment and byte counts must match hardware; `flexcop_dma_remap` uses `(dma_idx & FC_DMA_1)` rather than strict equality, so mixed/invalid bitmasks could silently pick DMA1.
- Study notes: DMA1 appears to carry TS/media data while DMA2 is routed to CA/network paths; timer-based delivery is supported by disabling remap and programming `dmatimer`.

## `sources/bpf-next/drivers/media/pci/b2c2/flexcop-pci.c`
- Purpose: PCI transport driver for FlexCopII/III cards, covering BAR mapping, IRQ setup, DMA setup, stream start/stop, and watchdog-based recovery.
- Important symbols/configuration: module params `enable_pid_filtering`, `irq_chk_intv`, `debug`; `struct flexcop_pci` stores BAR, two DMA channels, DMA1 cursor tracking, delayed watchdog work, and `flexcop_device *fc_dev`.
- Dependencies: `flexcop-common.h`, DMA helpers from `flexcop-dma.c`, higher-level core hooks such as `flexcop_device_initialize`, `flexcop_pid_feed_control`, `flexcop_pass_dmx_packets`, `flexcop_pass_dmx_data`, `flexcop_sram_set_dest`, and Linux PCI/workqueue/IRQ APIs.
- Integration role: binds PCI IDs, wires bus-specific callbacks into `struct flexcop_device`, configures DMA1 for demux streaming and DMA2 for CA/network SRAM targets, and translates hardware IRQs into demux packet/data submission.
- Risks: ISR has two modes with different assumptions: page-change IRQ sends whole 188-byte packet counts, timer IRQ sends arbitrary byte spans and must track wraparound correctly; `error:` path in ISR just unlocks and returns current `ret`, so invalid `cur_pos` silently drops handling; watchdog resets PID filters after three stalled checks, which is a recovery heuristic rather than a proven fix.
- Study notes: PID filtering changes interrupt strategy: with filtering enabled, timer IRQs are preferred for low-latency sparse traffic; teardown ordering is careful (`cancel_delayed_work_sync`, DMA exit, core exit, PCI exit), worth preserving if modifying probe/remove.

## `sources/bpf-next/drivers/media/pci/bt8xx/Kconfig`
- Purpose: Kconfig entry point for Brooktree/Conexant Bt8xx media support.
- Important symbols/configuration: `VIDEO_BT848` builds the analog/video core `bttv`; `DVB_BT8XX` builds DVB/ATSC support on top of it and depends on `VIDEO_BT848`.
- Dependencies: `VIDEO_BT848` requires `PCI`, `I2C`, `VIDEO_DEV`, `RC_CORE`, `MEDIA_RADIO_SUPPORT`; selects analog helpers like `VIDEO_TUNER`, `VIDEO_TVEEPROM`, and vb2 SG DMA. `DVB_BT8XX` selects frontend/tuner helpers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Integration role: establishes the build-time split between generic bttv analog support and bt878-based DVB transport support; `DVB_BT8XX` is not standalone.
- Risks: many `select` lines pull in legacy media subdrivers implicitly, so config changes can widen build surface; disabling `MEDIA_SUBDRV_AUTOSELECT` shifts more burden to manual dependency selection.
- Study notes: help text clarifies that DVB cards use the Bt8xx PCI bridge only for compressed MPEG transport and require software decoding.

## `sources/bpf-next/drivers/media/pci/bt8xx/Makefile`
- Purpose: build manifest for the bt8xx subtree.
- Important symbols/configuration: `bttv-objs` aggregates the analog core pieces including `btcx-risc.o` and audio/GPIO support; `obj-$(CONFIG_VIDEO_BT848)` emits `bttv.o`; `obj-$(CONFIG_DVB_BT8XX)` emits `bt878.o`, `dvb-bt8xx.o`, `dst.o`, `dst_ca.o`.
- Dependencies: adds include paths for `drivers/media/dvb-frontends` and `drivers/media/tuners`.
- Integration role: shows that `bt878.c` is compiled only for the DVB transport side, while the shared Bt8xx register layer and board definitions live under `bttv.o`.
- Risks: the explicit `ccflags-y` include path dependency is a sign of cross-directory coupling; renames in frontends/tuners headers can break this subtree without local source changes.
- Study notes: `btcx-risc.o` is shared utility code reused by `bttv`.

## `sources/bpf-next/drivers/media/pci/bt8xx/bt848.h`
- Purpose: register map and bit definitions for Bt848/Bt878-family chips, including video pipeline registers, GPIO/I2C, interrupt bits, and RISC DMA opcodes.
- Important symbols: device IDs (`PCI_DEVICE_ID_BT848/878/...`), register offsets like `BT848_IFORM`, `BT848_INT_STAT`, `BT848_GPIO_DMA_CTL`, RISC encodings like `BT848_RISC_WRITE`, `BT848_RISC_SKIP`, `BT848_RISC_SYNC`, and status bits used by capture code.
- Dependencies: pure header constants; consumed by `bttv`, `bt878`, and RISC-generation code.
- Integration role: central ABI contract with hardware. Driver code builds register values and DMA command streams entirely from these macros.
- Risks: many fields are raw bit masks with overlapping semantics across chip revisions; misuse is easy because some defines are function-0/video-space specific while bt878 audio/DVB code also accesses related offsets. Comments note documented errata/ambiguity, e.g. Bt848A-only registers.
- Study notes: the RISC section is especially important for DMA behavior: line boundaries, IRQ generation, and sync markers are encoded directly in memory, not via MMIO command queues.

## `sources/bpf-next/drivers/media/pci/bt8xx/bt878.c`
- Purpose: bt878 “audio function” side driver used by DVB/ATSC Bt8xx cards for DMA transport and GPIO control.
- Important symbols/configuration: globals `bt878_num`, `bt878[BT878_MAX]`, module params `verbose` and `debug`; DMA helpers `bt878_mem_alloc/free`, RISC builder `bt878_make_risc`/`bt878_risc_program`, stream controls `bt878_start`/`bt878_stop`, ISR `bt878_irq`, and GPIO RPC `bt878_device_control`.
- Dependencies: Linux PCI/DMA/IRQ APIs, `bt878.h`, `dst_priv.h`, and bttv GPIO helper exports such as `bttv_gpio_enable`, `bttv_write_gpio`, `bttv_read_gpio`.
- Integration role: owns coherent transport buffer plus RISC program memory, starts hardware DMA on the Bt878 function-1 side, signals block completion through `finished_block` and queued bottom-half work, and exposes board GPIO operations to the DST-based DVB layer.
- Risks: `bt878_make_risc` derives line/block geometry from fixed 128 KiB buffers and assumes final `line_count <= 255`; probe uses a global static device array instead of per-device allocation, so scaling is capped at `BT878_MAX`; ISR loops up to 20 times clearing pending causes, then hard-disables interrupts on lockup.
- Study notes: the generated RISC program issues an IRQ at each block boundary and encodes the previously completed block number in status bits; function naming reflects audio-origin register space, but operationally this file is a DVB DMA engine driver.

## `sources/bpf-next/drivers/media/pci/bt8xx/bt878.h`
- Purpose: bt878-specific register aliases, device structure, and public APIs used by the DVB transport side.
- Important symbols: interrupt/status bits (`BT878_AINT_STAT`, `BT878_ARISCI`, error flags), DMA/GPIO control bits (`BT878_AGPIO_DMA_CTL`, `BT878_RISC_EN`, `BT878_FIFO_EN`), `struct bt878`, and prototypes for `bt878_start`/`bt878_stop`.
- Dependencies: includes kernel IRQ/PCI/workqueue types plus shared `bt848.h` and `bttv.h`.
- Integration role: defines the in-memory contract shared by `bt878.c` and external DVB helpers, including DMA buffers, RISC memory, work item, GPIO lock, and per-device state like `finished_block`.
- Risks: `struct bt878` mixes hardware-facing state, GPIO control, and bottom-half scheduling in one mutable struct; callers must respect locking (`gpio_lock`) and the global array lifetime.
- Study notes: register aliases here sit on top of the generic Bt848 map but distinguish function-1/audio usage; `BT878_RISC_SYNC_MASK` hints that sync-or input flags are configurable by higher layers.

## `sources/bpf-next/drivers/media/pci/bt8xx/btcx-risc.c`
- Purpose: small shared allocator for coherent RISC DMA memory used by bt8xx/cx2388x-style engines.
- Important symbols/configuration: `btcx_riscmem_alloc`, `btcx_riscmem_free`, static debug param `btcx_debug`, and static allocation counter `memcnt`.
- Dependencies: PCI DMA API and `btcx-risc.h`.
- Integration role: provides a reusable memory container for drivers that generate hardware-executed RISC instruction streams; this file does allocation only, not instruction encoding.
- Risks: reallocation only frees when the existing buffer is smaller than requested, so oversized buffers persist; `memcnt` is global debug state only and not synchronization-protected.
- Study notes: freeing zeroes the struct with `memset`, so all callers must treat `struct btcx_riscmem` as invalid after `btcx_riscmem_free`.

## `sources/bpf-next/drivers/media/pci/bt8xx/btcx-risc.h`
- Purpose: shared type/prototype header for RISC instruction memory management.
- Important symbols: `struct btcx_riscmem` with `size`, `cpu`, `jmp`, and DMA address; `struct btcx_skiplist`; allocator/free prototypes.
- Dependencies: relies on kernel DMA types and `__le32` from including translation units.
- Integration role: lightweight interface between capture/DMA engines and the allocator in `btcx-risc.c`.
- Risks: header itself is minimal and does not include its own required type headers, so include-order correctness matters.
- Study notes: `jmp` suggests users may maintain a patchable jump slot inside the generated RISC program.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-audio-hook.c`
- Purpose: board-specific GPIO audio routing and one GPIO volume-control implementation split out from the larger board database.
- Important symbols: `winview_volume`; audio mode hooks like `gvbctv3pci_audio`, `gvbctv5pci_audio`, `avermedia_tvphone_audio`, `lt9415_audio`, `terratv_audio`, `winfast2000_audio`, `pvbt878p9b_audio`, `fv2000s_audio`, `windvr_audio`, `adtvk503_audio`.
- Dependencies: `bttv-audio-hook.h`, GPIO helper macros/functions such as `gpio_read`, `gpio_bits`, `gpio_inout`, `gpio_write`, and tuner enums from V4L2.
- Integration role: these functions are referenced from `bttv_tvcards[]` entries in `bttv-cards.c` through function pointers like `.audio_mode_gpio` and `.volume_gpio`.
- Risks: logic is heavily board-wiring-specific and often asymmetric between query (`set == 0`) and program (`set != 0`) paths; some comments explicitly mark untested or uncertain behavior (`fv2000s_audio`); many functions early-return for `radio_user`, which couples analog TV and radio routing state.
- Study notes: the hook API is simple but encodes a lot of legacy board quirks; if tracing audio issues, start from the board entry selecting one of these hooks.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-audio-hook.h`
- Purpose: declarations for board audio GPIO hooks and WinView volume control.
- Important symbols: prototypes for `winview_volume` and the various `*_audio` handlers taking `(struct bttv *, struct v4l2_tuner *, int set)`.
- Dependencies: `bttvp.h`, which supplies `struct bttv` and GPIO helper context.
- Integration role: allows the main board database and other bttv code to bind per-board audio control callbacks without including the implementation file directly.
- Risks: none in the header itself beyond the tight dependency on bttv-private types.
- Study notes: the function signatures make the control pattern explicit: same callback handles both state query and state programming based on `set`.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-cards.c`
- Purpose: the central bt8xx board database plus a large collection of board-detection, EEPROM parsing, GPIO mux/audio/radio helpers, tuner/audio subdevice setup, chipset quirks, and special board unlock/bootstrap routines.
- Important symbols/configuration: module params (`card[]`, `pll[]`, `tuner[]`, `svhs[]`, `remote[]`, `audiodev[]`, `audiomux[]`, `gpiomask`, `audioall`, `autoload`, `triton1`, `vsfx`, `latency`); card ID table `cards[]`; board definition array `bttv_tvcards[]`; init flow `bttv_idcard`, `bttv_init_card1`, `bttv_init_card2`, `bttv_init_tuner`; many board-specific helpers such as `flyvideo_gpio`, `miro_pinnacle_gpio`, `hauppauge_eeprom`, `avermedia_eeprom`, `osprey_eeprom`, `gv800s_muxsel/init`, `kodicom4400r_muxsel/init`, `PXC200_muxsel/init`, `init_RTV24`, `init_PCI8604PW`, `pvr_boot`.
- Dependencies: `bttvp.h`, V4L2/I2C tuner and audio subdevice APIs, firmware loading, PCI helpers, TEA575x radio support, Bt848 register macros, and audio hook callbacks from `bttv-audio-hook.c`.
- Integration role: this file translates raw PCI subsystem IDs, EEPROM contents, and GPIO observations into a populated `struct bttv` policy: input topology, tuner type, radio/remote presence, GPIO audio routing, optional DVB flagging, subdevice probing, and hardware-specific initialization.
- Risks: heavy mutation of global/static configuration and in-place edits to `bttv_tvcards[]` for overrides make behavior order-dependent; many helpers rely on magic GPIO values or undocumented CPLD/microcontroller state machines; board detection frequently falls back to heuristics or user overrides, so wrong card typing can misroute GPIO, audio, or mux control.
- Study notes: for this subset, the most relevant architectural pattern is “data-driven board entry plus optional hook”; follow `bttv_idcard` to choose a board, then `bttv_init_card1/2` for side effects, then `bttv_init_tuner` and audio probing for device composition.
