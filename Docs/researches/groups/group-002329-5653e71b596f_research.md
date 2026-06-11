## `sources/bpf-next/drivers/most/most_snd.c`
Purpose: ALSA PCM adapter for MOST synchronous audio channels. It binds `most_component comp` into MOST core, turns MOST channel config into ALSA PCM devices, and copies audio between MOST MBOs and ALSA ring buffers.

Important symbols/configuration: `struct channel` tracks PCM runtime state, copy routine, playback kthread, and ring positions; `struct sound_adapter` groups channels per `most_interface`; `MOST_PCM_INFO` sets fixed mmap/interleaved/block-transfer capabilities; `split_arg_list()` parses configfs-style audio format strings like `<channels>x<samplebits>`; `audio_set_hw_params()` hard-codes 48 kHz and validates `cfg->subbuffer_size == channels * sample_bytes`; `pcm_prepare()` selects endian-conversion copy helpers (`swap_copy16/24/32`) based on ALSA format and direction.

Dependencies: ALSA core/PCM APIs, MOST core (`most_register_component`, `most_start_channel`, `most_get_mbo`, `most_submit_mbo`, completion callbacks), kernel threading/waitqueues, linked-list management.

Integration role: `audio_probe_channel()` creates PCM devices per MOST channel, `cfg_complete` registers the card once configuration is complete, `audio_rx_completion()` feeds capture into ALSA buffers, and `audio_tx_completion()` wakes the playback thread so TX MBOs can be filled from ALSA.

Risks: lifetime/concurrency is delicate because completions dereference `channel->substream` and ring state without explicit locking; `copy_data()` assumes buffer/frame geometry stays consistent with runtime setup; TX uses a kthread only for playback, while RX completion runs in callback context; failure paths call `release_adapter()` broadly, so mixed-channel probe failures can tear down other channels on the same adapter.

Study notes: trace `audio_probe_channel() -> pcm_open()/prepare()/trigger() -> copy_data()` for the main data path. The driver only supports synchronous MOST audio with fixed 48 kHz and derives sample format entirely from the external `arg_list` plus `cfg->subbuffer_size`.

## `sources/bpf-next/drivers/most/most_usb.c`
Purpose: USB hardware-dependent MOST driver. It exposes USB endpoints as a `most_interface`, translates MBO enqueue/dequeue into bulk URBs, handles hardware-specific stream padding, and offers DRCI register access via sysfs for supported INIC devices.

Important symbols/configuration: `struct most_dev` is the central per-interface object holding endpoint metadata, channel config/caps, URB anchors, health flags, DCI device, and network-info polling state. `get_stream_frame_size()` and `padding_active[]` implement USB padding mode for `MOST_CH_SYNC` and some `MOST_CH_ISOC` cases. `hdm_enqueue()` builds bulk URBs and uses coherent DMA (`hdm_dma_alloc/free`). `hdm_configure_channel()` normalizes `buffer_size`, computes `extra_len`, and enables sync endpoints for async channels. Sysfs attributes (`ni_state`, `packet_bandwidth`, `mep_*`, `arb_*`, `sync_ep`) are backed by `drci_rd_reg()`/`drci_wr_reg()`.

Dependencies: USB core, MOST interface registration, workqueues/timers, DMA-coherent buffers, sysfs/device model, endpoint descriptors from the active USB alternate setting.

Integration role: `hdm_probe()` enumerates endpoints into MOST channel capabilities, registers the interface with MOST core, and conditionally creates a child DCI sysfs device. Runtime data transfer flows through `hdm_enqueue()` and completion handlers `hdm_write_completion()` / `hdm_read_completion()`. `hdm_request_netinfo()` starts periodic DRCI polling for link/MAC delivery.

Risks: padding logic mutates `mbo->buffer_length` / `processed_length` in place and depends on exact frame-size math; error recovery uses per-channel health flags plus deferred `usb_clear_halt`, so stale channel state can block traffic; `wq_netinfo()` dereferences `mdev->usb_device` from work context, relying on disconnect ordering and timer/work cancellation to avoid use-after-free; async RX halt recovery assumes the USB async interface always has exactly two endpoints.

Study notes: the key split is control-plane setup in `hdm_probe()/hdm_configure_channel()` versus fast path in `hdm_enqueue()` and URB completions. For behavior differences, compare async vs sync/isoc channels and watch where `padding_active` flips transfer sizing.

## `sources/bpf-next/drivers/mtd/Kconfig`
Purpose: top-level Kconfig menu for the MTD subsystem and its user-facing translation layers.

Important symbols/configuration: `MTD` is the root tristate and implies `NVMEM`; `MTD_TESTS` is intentionally module-only and flagged dangerous; block-oriented consumers are split among `MTD_BLOCK`, `MTD_BLOCK_RO`, `FTL`, `NFTL`, `INFTL`, `RFD_FTL`, `SSFDC`, `SM_FTL`, `MTD_SWAP`; crash-log paths are `MTD_OOPS` and `MTD_PSTORE`; `MTD_PARTITIONED_MASTER` changes the partition/master exposure model; `MTD_VIRT_CONCAT` depends on that altered model.

Dependencies: downstream menus sourced from `parsers`, `chips`, `maps`, `devices`, `nand`, `lpddr`, `spi-nor`, `ubi`, `hyperbus`; many options gate on `BLOCK`, `SWAP`, `PSTORE_BLK`, or NAND core/ECC symbols.

Integration role: drives which MTD core pieces, translation layers, and subdirectories get compiled and exposes the policy decisions that the Makefiles consume.

Risks: several options expose destructive or weakly safe behavior (`MTD_TESTS`, writable block emulation, NFTL write support, swap-on-MTD). `MTD_PARTITIONED_MASTER` changes device topology semantics, which can affect userspace assumptions.

Study notes: read this together with `drivers/mtd/Makefile`; the Kconfig naming maps directly onto object inclusion. The comments make the intended safety boundaries explicit.

## `sources/bpf-next/drivers/mtd/Makefile`
Purpose: build manifest for MTD core, translation layers, and subdirectories.

Important symbols/configuration: `obj-$(CONFIG_MTD) += mtd.o` builds the core aggregate from `mtdcore.o mtdsuper.o mtdconcat.o mtdpart.o mtdchar.o`, plus optional `mtd_virt_concat.o`. `obj-$(CONFIG_MTD_BLKDEVS)` and related lines wire Kconfig selections to user-facing block/FTL/logging modules. `nftl-objs` and `inftl-objs` show multi-object module composition.

Dependencies: directly mirrors symbols from `drivers/mtd/Kconfig`; always descends into `parsers/`, `chips/`, `lpddr/`, `maps/`, `devices/`, `nand/`, `tests/`, while `spi-nor/`, `ubi/`, and `hyperbus/` stay conditional.

Integration role: connects subsystem configuration to final link products and reveals the boundary between the core `mtd.o` aggregate and optional modules.

Risks: `obj-y += tests/` means the tests directory is always traversed, even if individual test objects are gated internally; understanding actual built artifacts requires both this file and each subdir’s Makefile/Kconfig.

Study notes: use this as the entry point for “what object implements what Kconfig symbol” before diving into source.

## `sources/bpf-next/drivers/mtd/chips/Kconfig`
Purpose: Kconfig for low-level RAM/ROM/NOR flash chip drivers, especially CFI/JEDEC probing and geometry options.

Important symbols/configuration: `MTD_CFI` and `MTD_JEDECPROBE` both select `MTD_GEN_PROBE` and `MTD_CFI_UTIL`; `MTD_CFI_ADV_OPTIONS` unlocks byte-swap and geometry pruning; the `choice` among `MTD_CFI_NOSWAP`, `MTD_CFI_BE_BYTE_SWAP`, `MTD_CFI_LE_BYTE_SWAP` controls command/query endianness assumptions; `MTD_CFI_GEOMETRY` enables fine-grained bus-width/interleave symbols (`MTD_MAP_BANK_WIDTH_*`, `MTD_CFI_I*`); `MTD_OTP` enables protection-register support; command-set modules are `MTD_CFI_INTELEXT`, `MTD_CFI_AMDSTD`, `MTD_CFI_STAA`; simple map-backed memories are `MTD_RAM`, `MTD_ROM`, `MTD_ABSENT`; `MTD_XIP` gates execute-in-place-aware behavior.

Dependencies: many symbols depend on `MTD_GEN_PROBE`; some are architecture-limited (`ARCH_IXP4XX`, `HAS_IOMEM`, `ARCH_MTD_XIP`, `!SMP`).

Integration role: determines which chip-command-set drivers and compile-time geometry specializations become available to the MTD core and map drivers.

Risks: geometry pruning can shrink kernel size but may silently exclude actual hardware layouts; byte-swap selection affects probe command correctness; `MTD_OTP` and `MTD_XIP` both opt into behavior with sharp correctness requirements.

Study notes: this file explains why the large CFI command-set drivers contain so many compile-time branches and optional callbacks.

## `sources/bpf-next/drivers/mtd/chips/Makefile`
Purpose: build manifest for chip-level MTD drivers and probe helpers.

Important symbols/configuration: unconditional `chipreg.o` under `CONFIG_MTD`; `cfi_probe.o`, `cfi_util.o`, `gen_probe.o`, `jedec_probe.o` are split helper/probe layers; command-set implementations map to `CONFIG_MTD_CFI_STAA`, `CONFIG_MTD_CFI_AMDSTD`, `CONFIG_MTD_CFI_INTELEXT`; simple memory mappings are `map_ram.o`, `map_rom.o`, `map_absent.o`.

Dependencies: consumes the symbols declared in `drivers/mtd/chips/Kconfig`.

Integration role: this is the immediate build bridge from chip-driver Kconfig options to the command-set source files like `cfi_cmdset_0001.c` and `cfi_cmdset_0002.c`.

Risks: none beyond normal Kbuild coupling, but it shows that probe/generic infrastructure and command-set logic are intentionally separated.

Study notes: pair this with the top-level MTD Makefile to see that chip drivers are a subcomponent beneath the generic MTD core, not standalone modules.

## `sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0001.c`
Purpose: Intel/Sharp CFI command-set NOR flash driver (`0x0001`), also exported as aliases `0003` and `0200`. It builds `mtd_info`, probes/normalizes vendor PRI data, manages erase regions, and implements read/write/erase/lock/OTP/XIP/suspend/resume/reset flows.

Important symbols/configuration: `cfi_cmdset_0001()` is the constructor, installing default MTD ops and loading PRI data with `read_pri_intelext()`. Fixup tables (`cfi_fixup_table`, `jedec_fixup_table`, `fixup_table`) encode vendor/device quirks: Atmel PRI conversion, Sharp partition config reset, ST timeout/geometry fixes, power-up lock handling, buffer-write enablement. `cfi_intelext_setup()` expands erase-region metadata and allocates per-region `lockmap`. `cfi_intelext_partition_fixup()` rewrites `cfi_private` into virtual chips when hardware partitions are exposed. Core state arbitration is in `chip_ready()`, `get_chip()`, `put_chip()`. Data-path ops are `cfi_intelext_read`, `cfi_intelext_write_words`, `cfi_intelext_writev`/`write_buffers`, `cfi_intelext_erase_varsize`, lock/unlock helpers, and OTP walkers under `CONFIG_MTD_OTP`. XIP-specific wait logic is substantial and compiled under `CONFIG_MTD_XIP`.

Dependencies: CFI/map/MTD infrastructure, chip state machine enums in `struct flchip`, reboot notifier, optional OTP/XIP support, helper header `fwh_lock.h`.

Integration role: one of the primary NOR backends selected by `CONFIG_MTD_CFI_INTELEXT`; it attaches to a probed `map_info`, owns command sequencing, and guarantees flash reset on reboot/unload.

Risks: complex concurrency across partitions and shared physical chips; many operations depend on exact chip state transitions and suspend/resume semantics; PRI parsing uses variable-length structures with iterative reallocation; fixups deliberately rewrite hardware-reported capabilities, so bad identification can misconfigure write/lock behavior; OTP and power-up-lock restore paths are destructive if wrong.

Study notes: study in layers: constructor/fixups, `cfi_intelext_setup()`, chip arbitration (`get_chip`/`put_chip`), then one operation path such as buffer write or erase. The virtual-partition rewrite in `cfi_intelext_partition_fixup()` is a key architectural detail because it changes how later code sees chip topology.

## `sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0002.c`
Purpose: AMD/Fujitsu CFI command-set NOR flash driver (`0x0002`), also aliased as `0006` and `0701`. It implements probe/fixup, read/write/erase, OTP/SecSi support, panic-write support, optional PPB locking, XIP, and suspend/resume/reset behavior.

Important symbols/configuration: `cfi_cmdset_0002()` constructs `mtd_info`, installs defaults, reads AMD PRI, validates versions up to `1.5`, applies fixups, and sets unlock addresses. Fixup tables handle broken CFI boot-block reporting, Atmel PRI conversion, SecSi enablement, old SST sector geometry, S29GL/S29NS geometry repair, write-buffer enablement, and device quirks like `CFI_QUIRK_DQ_TRUE_DATA`. `cfi_use_status_reg()` / `cfi_check_err_status()` switch polling mode for devices that require status-register completion instead of DQ toggling. Core arbitration is in `get_chip()` / `put_chip()`, with Micron M29EW-specific erase suspend/resume workarounds. Writes split into word and buffer paths (`do_write_oneword*`, `do_write_buffer*`), plus `cfi_amdstd_panic_write()` for crash logging. OTP handling is built around SecSi-style entry/exit helpers and `cfi_amdstd_otp_walk()`. Advanced sector protection (PPB) support is conditionally enabled from device tree when supported.

Dependencies: MTD/map/CFI/XIP infrastructure, reboot notifier, optional OF/device-tree property `use-advanced-sector-protection`, `fwh_lock.h`, crash-log consumers via `_panic_write`.

Integration role: selected by `CONFIG_MTD_CFI_AMDSTD` as the AMD/Fujitsu NOR backend; it adapts raw flash command protocols to generic MTD operations and supports vendor-specific protection/OTP behaviors.

Risks: heavy reliance on vendor quirks and broken-table repairs; timeout handling mixes CFI-derived values with conservative fallbacks; panic-write path intentionally bypasses normal locking, so it trades safety for survivability; PPB unlock re-locks sectors by scanning the whole chip and assumes locking state can be restored correctly; M29EW suspend/resume bugs require command/delay sequencing that is easy to regress.

Study notes: compare this file against `cfi_cmdset_0001.c` to see the two major NOR command-set state machines. The most distinctive parts here are status-register polling support, SecSi/OTP logic, panic-write support, and PPB locking driven by device-tree opt-in.
