## `sources/bpf-next/arch/sh/boards/mach-x3proto/ilsel.c`
Purpose: SH-X3 proto helper for programming ILSEL interrupt mux registers and tracking allocated interrupt levels. Key symbols: `ilsel_level_map`, `ilsel_offset()`, `mk_ilsel_addr()`, `mk_ilsel_shift()`, `ilsel_enable()`, `ilsel_enable_fixed()`, `ilsel_disable()`. Dependencies/integration: uses raw MMIO, bitmap/bitops helpers, and `ilsel_source_t` from `<mach/ilsel.h>`; board setup code consumes returned bit numbers as IRQ identifiers. Risks/study notes: `ilsel_enable()` has no exhaustion check for all 15 levels, fixed-level API trusts caller’s `level` range, and the software bit index/IRQ numbering intentionally runs reversed to match hardware IRL layout.

## `sources/bpf-next/arch/sh/boards/mach-x3proto/setup.c`
Purpose: board file registering X3 prototype devices and wiring their IRQs/GPIO-backed keys. Key symbols: platform devices/resources for `heartbeat`, `smc91x`, `r8a66597_hcd`, `m66592_udc`, `gpio-keys`; `x3proto_init_irq()`, `x3proto_devices_setup()`, `x3proto_setup()`, `mv_x3proto`. Dependencies/integration: depends on `x3proto_gpio_setup()`, `x3proto_gpio_chip`, ILSEL APIs, SMP ops, and several subsystem platform-data structs. Risks/study notes: device IRQ resources are filled dynamically from `ilsel_enable()`, setup order matters because GPIO setup happens only after IRL/ILSEL reconfiguration, and failure after some ILSEL allocations does not unwind them.

## `sources/bpf-next/arch/sh/boards/of-generic.c`
Purpose: generic SH machine vector for DT-booted systems, including IRQ init, reserved-memory scan, model naming, and SMP method selection. Key symbols: `dummy_smp_ops`, `sh_of_smp_probe()`, `sh_of_mem_reserve()`, `sh_of_setup()`, `sh_of_init_irq()`, `sh_of_clk_init()`, `sh_of_generic_mv`. Dependencies/integration: uses OF CPU iteration, irqchip init, optional `of_clk_init()`, SH machine-vector globals, and weak arch hooks. Risks/study notes: falls back to dummy SMP ops if no `enable-method` matches `__cpu_method_of_table`; `mv_irq_demux` is explicitly a temporary pass-through.

## `sources/bpf-next/arch/sh/boot/Makefile`
Purpose: top-level SH boot-image build rules for `zImage`, `romImage`, `uImage`, binary/srec outputs, and compression variants. Key symbols/config: `suffix_y` selection by `CONFIG_KERNEL_*`, computed `KERNEL_MEMORY`, `KERNEL_LOAD`, `KERNEL_ENTRY`, exported config offsets. Dependencies/integration: drives `compressed/` and `romimage/` sub-builds and standard kernel build helpers like `objcopy`, `uimage`, `gzip`, `lzma`, `xzkern`. Risks/study notes: address arithmetic is shell-evaluated from Kconfig constants, so wrong board memory config propagates directly into boot ABI/load addresses.

## `sources/bpf-next/arch/sh/boot/compressed/Makefile`
Purpose: links the compressed-loader stub plus embedded compressed kernel payload. Key symbols/config: `OBJECTS`, `IMAGE_OFFSET`, `LDFLAGS_vmlinux`, `LDFLAGS_piggy.o`, `OBJCOPYFLAGS += -R .empty_zero_page`. Dependencies/integration: consumes shared lib shift helpers and emits `piggy.o` from `vmlinux.bin.$(suffix_y)` plus script. Risks/study notes: 32-bit and non-32-bit loaders compute different load offsets; stripping `.empty_zero_page` here is part of the boot image contract.

## `sources/bpf-next/arch/sh/boot/compressed/ashiftrt.S`
Purpose: thin wrapper pulling in the common arithmetic-shift-right runtime helper for the compressed loader. Dependencies/integration: includes `../../lib/ashiftrt.S` so the loader can link libgcc-like routines without separate library resolution. Study note: no local logic; behavior lives entirely in the shared assembly include.

## `sources/bpf-next/arch/sh/boot/compressed/ashldi3.c`
Purpose: wrapper exposing the common 64-bit left-shift helper to the compressed loader. Dependencies/integration: includes `../../../../lib/ashldi3.c` directly. Study note: build reuses generic kernel helper source instead of duplicating logic.

## `sources/bpf-next/arch/sh/boot/compressed/ashlsi3.S`
Purpose: wrapper for shared 32-bit arithmetic left-shift assembly helper. Dependencies/integration: includes `../../lib/ashlsi3.S`. Study note: no SH-boot-specific behavior here.

## `sources/bpf-next/arch/sh/boot/compressed/ashrsi3.S`
Purpose: wrapper for shared 32-bit arithmetic right-shift helper. Dependencies/integration: includes `../../lib/ashrsi3.S`. Study note: kept as a direct include to satisfy standalone loader linkage.

## `sources/bpf-next/arch/sh/boot/compressed/head_32.S`
Purpose: 32-bit compressed-kernel entry stub that relocates itself if needed, clears BSS, sets stack, decompresses, and jumps to the real kernel. Key symbols: `startup`, `clear_bss`, `init_sr`, `stack_start`, `decompress_kernel`, `kernel_start_addr`, fake `HdrS` header block. Dependencies/integration: relies on linker symbols (`__bss_start`, `_end`, `_text`) and `decompress_kernel()` from `misc.c`; embeds bzImage-compatible header metadata for tooling/kexec parsing. Risks/study notes: relocation loop copies backward in 32-byte chunks and assumes cache/MMIO semantics per CPU; final kernel entry address differs by `CONFIG_32BIT`.

## `sources/bpf-next/arch/sh/boot/compressed/head_64.S`
Purpose: SHmedia/64-bit compressed-loader entry that establishes TLB/cache state, clears BSS, decompresses, disables MMU again, and branches to decompressed kernel. Key symbols/config: fixed TLB macros (`MMUIR_*`, `MMUDR_*`), cache init values, `startup`. Dependencies/integration: depends on SH5 register/TLB headers and `decompress_kernel`. Risks/study notes: this is tightly coupled to early MMU/cache hardware state and hard-codes a jump to `CONFIG_MEMORY_START + 0x2000`; correctness depends on those boot ABI assumptions.

## `sources/bpf-next/arch/sh/boot/compressed/lshrsi3.S`
Purpose: wrapper for logical right-shift helper used by the compressed loader. Dependencies/integration: includes `../../lib/lshrsi3.S`. Study note: no local behavior.

## `sources/bpf-next/arch/sh/boot/compressed/misc.c`
Purpose: minimal runtime for the compressed loader: decompression, tiny `memset`/`memcpy`, stack protector stubs, and emergency error handling. Key symbols: `output`, `free_mem_ptr`, `HEAP_SIZE`, `decompress_kernel()`, `__stack_chk_fail()`, `user_stack`, `stack_start`. Dependencies/integration: conditionally includes one decompressor implementation from `lib/`, uses `_text/_end` linker symbols and `__pa()`. Risks/study notes: `puts()` is stubbed out, heap sizing changes sharply for bzip2, no allocator is shown here beyond the globals expected by decompressor backends, and fatal errors spin forever.

## `sources/bpf-next/arch/sh/boot/compressed/misc.h`
Purpose: tiny interface for the compressed-loader support code. Key symbols: declarations for `decompress_kernel()`, `ftrace_stub()`, `arch_ftrace_ops_list_func()`. Integration role: lets assembly/linker-referenced symbols resolve cleanly in the standalone boot stub.

## `sources/bpf-next/arch/sh/boot/dts/Makefile`
Purpose: build rule for embedding a configured DTB object into the SH boot image. Key config: `obj-$(CONFIG_BUILTIN_DTB) += $(addsuffix .dtb.o, $(CONFIG_BUILTIN_DTB_NAME))`. Integration role: converts the selected built-in DTB name list into linked objects.

## `sources/bpf-next/arch/sh/boot/romimage/Makefile`
Purpose: rules for constructing `romImage`, especially the ROM/MMC-friendly wrapper around `zImage` and zero-page data. Key symbols/config: optional `CONFIG_ROMIMAGE_MMCIF` loader object/load address, `LDFLAGS_vmlinux`, `OBJCOPYFLAGS += -j .empty_zero_page`, `piggy.o` built from `zeropage.bin` plus `zImage`. Risks/study notes: boot ABI depends on preserving only `.empty_zero_page` from the wrapper image.

## `sources/bpf-next/arch/sh/boot/romimage/head.S`
Purpose: early `romImage` entry code that runs board-specific ROM setup, optionally self-loads via MMCIF, copies zero-page data to `_text`, then jumps into appended `zImage`. Key symbols: `romstart`, `empty_zero_page_dst`, `extra_data_size`, optional `mmcif_loader`. Dependencies/integration: includes `<mach/romimage.h>` for board setup and coordinates layout with `romimage/Makefile`. Risks/study notes: data layout is position-sensitive; the MMCIF path adjusts by `PAGE_SIZE` and computed offsets rather than reloc tables.

## `sources/bpf-next/arch/sh/boot/romimage/mmcif-sh7724.c`
Purpose: SH7724-specific ROM loader that reads `romImage` blocks from MMC into RAM. Key symbols: `mmcif_loader()`, pin/clock control register constants, `MMCIF_PROGRESS_*`. Dependencies/integration: calls `mmcif_update_progress()`, `sh_mmcif_boot_init()`, and `sh_mmcif_boot_do_read()` from external MMCIF support, and is selected by `CONFIG_ROMIMAGE_MMCIF`. Risks/study notes: hard-codes source block 512 and board-specific pinmux/clock sequencing; it assumes `no_bytes` can be rounded to `SH_MMCIF_BBS` blocks safely.

## `sources/bpf-next/arch/sh/cchips/Kconfig`
Purpose: Kconfig menu for SuperH companion-chip support, currently the HD64461 family. Key config: `HD6446X_SERIES`, choice `HD64461`, `HD64461_IRQ`, `HD64461_ENABLER`. Integration role: gates the companion-chip driver build and exposes the chained parent IRQ number as configuration. Study note: IRQ default `52` is treated as a platform contract elsewhere.

## `sources/bpf-next/arch/sh/cchips/hd6446x/Makefile`
Purpose: companion-chip build rules. Key config: builds `hd64461.o` under `CONFIG_HD64461`, and sets `ccflags-y := -Werror`. Risk note: warnings in this directory are build-breaking.

## `sources/bpf-next/arch/sh/cchips/hd6446x/hd64461.c`
Purpose: support for the HD64461 companion chip’s interrupt controller and optional PCMCIA enable path. Key symbols: mask/unmask handlers, `hd64461_irq_chip`, `hd64461_irq_demux()`, `setup_hd64461()`. Dependencies/integration: uses chip register macros from `<asm/hd64461.h>`, allocates a chained IRQ domain via `irq_alloc_descs()`, and hangs off `CONFIG_HD64461_IRQ`. Risks/study notes: demux scans pending bits linearly; parent INTC setup is partly CPU-specific and in-file; optional enabler only special-cases IRQ line 13.

## `sources/bpf-next/arch/sh/drivers/Kconfig`
Purpose: SH driver menu glue. Key config: sources DMA and companion-chip menus; defines `HEARTBEAT` and `PUSH_SWITCH`. Integration role: top-level enablement for board/arch-local drivers.

## `sources/bpf-next/arch/sh/drivers/Makefile`
Purpose: SH driver build aggregation. Key config: always builds `dma/` and `platform_early.o`; conditionally adds PCI, push-switch, and heartbeat drivers. Integration role: maps Kconfig selections to object lists.

## `sources/bpf-next/arch/sh/drivers/dma/Kconfig`
Purpose: configuration for legacy SH DMA stack plus Dreamcast/SH7760 adjunct DMA units. Key config: `SH_DMA`, `SH_DMA_IRQ_MULTI`, `SH_DMA_API`, `NR_ONCHIP_DMA_CHANNELS`, `SH_DMABRG`, `PVR2_DMA`, `G2_DMA`. Integration role: shapes IRQ mapping logic, channel counts, and which DMA backends/sysfs/API pieces are compiled. Study notes: `SH_DMA_API` explicitly conflicts conceptually with dmaengine use.

## `sources/bpf-next/arch/sh/drivers/dma/Makefile`
Purpose: DMA driver object selection. Key config: `dma-sh.o dma-api.o dma-sysfs.o` under `CONFIG_SH_DMA_API`, plus optional `dma-pvr2.o`, `dma-g2.o`, `dmabrg.o`. Integration role: ties the legacy DMA API to backend implementations.

## `sources/bpf-next/arch/sh/drivers/dma/dma-api.c`
Purpose: core registry and user-facing API for SH legacy DMA controllers. Key symbols: `registered_dmac_list`, `get_dma_info()`, `get_dma_channel()`, `request_dma()`, `free_dma()`, `dma_xfer()`, `register_dmac()`, `unregister_dmac()`, `/proc/dma`. Dependencies/integration: built around `struct dma_info`/`dma_ops`, creates platform devices and per-channel sysfs files via `dma_create_sysfs_files()`. Risks/study notes: many call paths assume `get_dma_info()` and channel lookup succeed; `request_dma()` does not guard against `channel == NULL`; channel numbering intentionally reassigns virtual channels across all registered DMACs.

## `sources/bpf-next/arch/sh/drivers/dma/dma-g2.c`
Purpose: Dreamcast G2 bus DMA backend plugged into the SH DMA API. Key symbols: hardware descriptor structs, `g2_dma_interrupt()`, `g2_xfer_dma()`, `g2_get_residue()`, `g2_dma_info`. Dependencies/integration: uses Dreamcast `HW_EVENT_G2_DMA`, `G2_NR_DMA_CHANNELS`, cache flush helpers, and `register_dmac()`. Risks/study notes: requires 32-byte alignment for source/destination and silently rounds transfer size up; destination address is rebased into G2 window and mode is inverted before programming hardware.

## `sources/bpf-next/arch/sh/drivers/dma/dma-pvr2.c`
Purpose: DMA backend for Dreamcast PowerVR2, layered on top of a cascaded SH DMAC channel. Key symbols: `pvr2_dma_interrupt()`, `pvr2_request_dma()`, `pvr2_xfer_dma()`, `xfer_complete`, `PVR2_CASCADE_CHAN`. Dependencies/integration: requests the PVR2 IRQ and separately reserves the cascade SH DMAC channel. Risks/study notes: residue reporting is just a boolean completion flag, not a byte count; init logs IRQ registration failure but still proceeds to request the cascade channel and register the DMAC.

## `sources/bpf-next/arch/sh/drivers/dma/dma-sh.c`
Purpose: main backend for on-chip SH DMACs, including TEI and DMAE error handling. Key symbols: base/IRQ mapping helpers, `calc_xmit_shift()`, `dma_tei()`, `sh_dmac_configure_channel()`, `sh_dmac_xfer_dma()`, `dmaor_reset()`, `dmae_irq_init()`, `sh_dmac_info`. Dependencies/integration: depends on CPU/SoC register headers, optional second DMAC base, and the legacy DMA API. Risks/study notes: channel register addressing skips over shared `DMAOR`; single-address transfers intentionally avoid writing unspecified `SAR/DAR`; init failure after partial DMAE setup has limited unwind paths.

## `sources/bpf-next/arch/sh/drivers/dma/dma-sysfs.c`
Purpose: sysfs exposure for the SH DMA API and per-channel configuration. Key symbols: custom `dma` bus, root `devices` attribute, per-channel `dev_id`, `config`, `mode`, `count`, `flags`, and `dma_create_sysfs_files()`. Dependencies/integration: relies on `to_dma_channel()` and `struct dma_channel.dev` embedding from the DMA core. Risks/study notes: top-level `devices` loop only scans channels `0..15`, which can under-report larger virtual-channel spaces; `dma_store_dev_id()` uses raw `strcpy()` from sysfs input.

## `sources/bpf-next/arch/sh/drivers/dma/dmabrg.c`
Purpose: IRQ demux/registration layer for the SH7760 DMABRG special DMA block. Key symbols: `dmabrg_irq()`, `dmabrg_request_irq()`, `dmabrg_free_irq()`, `dmabrg_handlers`, `DMABRGCR` bit layout. Dependencies/integration: optionally reserves DMAC channel 0, manipulates DMABRG/DMAC registers directly, and exposes a small callback-based API to other drivers. Risks/study notes: handler dispatch assumes registered callbacks are non-NULL for any enabled source; no locking is used by design for audio latency.

## `sources/bpf-next/arch/sh/drivers/heartbeat.c`
Purpose: generic platform driver that turns a memory-mapped LED bank into a load-average heartbeat. Key symbols: `heartbeat_toggle_bit()`, `heartbeat_timer()`, `heartbeat_drv_probe()`, `default_bit_pos`. Dependencies/integration: consumes a single MMIO resource and optional `struct heartbeat_data` from platform data. Risks/study notes: `bit`/`up` in the timer callback are `static`, so all devices share animation state; no remove path is shown, so lifecycle is init-only in this file.

## `sources/bpf-next/arch/sh/drivers/pci/Makefile`
Purpose: selects SH PCI/PCIe core files, SoC backends, and board fixups. Key config: common core always includes `common.o pci.o`; CPU subtype picks `pci-sh7751.o`, `pci-sh7780.o`, or `pcie-sh7786.o`; board configs add fixup files. Integration role: build matrix connecting generic PCI core with host-controller and board routing code.

## `sources/bpf-next/arch/sh/drivers/pci/common.c`
Purpose: common helpers for early PCI config access, 66MHz capability probing, and delayed re-enable timers for PCI error IRQs. Key symbols: `fake_pci_dev()`, `EARLY_PCI_OP` accessors, `pci_is_66mhz_capable()`, `pcibios_enable_timers()`, `pcibios_handle_status_errors()`. Dependencies/integration: used by host-controller init code before full `pci_dev` structures exist. Risks/study notes: fake device/bus objects are static and reused, so only safe in the narrow early-init context shown.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-dreamcast.c`
Purpose: PCI fixup for the Dreamcast Broadband Adapter bridge. Key symbols: `gapspci_fixup_resources()`, `DECLARE_PCI_FIXUP_HEADER`, `pcibios_map_platform_irq()`. Dependencies/integration: patches BAR/resource state after enumeration and declares coherent DMA memory in a known GAPSPCI window. Risks/study notes: fixup assumes the supported device is the Sega BBA and effectively hard-codes non-BAR DMA aperture knowledge.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-landisk.c`
Purpose: LANDISK board-specific PCI IRQ routing and SH7751 PCIC register fixup. Key symbols: `pcibios_map_platform_irq()`, `pci_fixup_pcic()`. Dependencies/integration: uses `evt2irq()` and `pci_write_reg()`/`pci-sh4.h` constants. Risks/study notes: slot/pin mapping is hand-coded and rejects out-of-range requests; PCIC timing/memory setup mirrors board assumptions.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-r7780rp.c`
Purpose: minimal IRQ routing for Highlander R7780RP PCI slots. Key symbol: `pcibios_map_platform_irq()` returning `evt2irq(0xa20) + slot`. Integration role: board hook used by generic PCI scan.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-rts7751r2d.c`
Purpose: IRQ routing and PCIC register setup for RTS7751R2D/LBOXRE2 boards. Key symbols: `rts7751r2d_irq_tab`, `lboxre2_irq_tab`, `pcibios_map_platform_irq()`, `pci_fixup_pcic()`. Dependencies/integration: switches routing by `mach_is_lboxre2()`, then programs SH7751 PCIC local/interrupt registers. Risks/study notes: slot index is used directly into fixed arrays with no visible bounds check.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-sdk7780.c`
Purpose: IRQ routing table for SDK7780SE03. Key symbols: four `sdk7780_irq_tab` rows indexed by `pin-1` and `slot`, `pcibios_map_platform_irq()`. Risks/study notes: the mapping uses direct array indexing with no guard, so caller validity matters.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-sdk7786.c`
Purpose: command-line and FPGA-controlled PCIe slot muxing for SDK7786. Key symbols: `slot4en`, `pcibios_setup()`, `sdk7786_pci_init()`, FPGA `PCIECR` bits. Dependencies/integration: runs at `postcore_initcall`, reading/writing FPGA mux state before PCIe enumeration. Risks/study notes: slot 4 activation can intentionally make slot 3 unreachable and returns `-EBUSY` if presence resistors indicate a conflict.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-se7751.c`
Purpose: IRQ mapping and full PCIC setup for the SH7751 Solution Engine. Key symbols: `pcibios_map_platform_irq()`, `PCIC_WRITE/READ`, `pci_fixup_pcic()`. Dependencies/integration: copies bus-controller timing registers from CPU BSC into PCIC and sets host bridge config/BAR windows. Risks/study notes: relies on volatile raw register access and strong assumptions about SDRAM timing equivalence.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-sh03.c`
Purpose: IRQ routing for SH03 PCI devices and downstream bridge traffic. Key symbol: `pcibios_map_platform_irq()`. Risks/study notes: bus 0 uses slot-specific mapping, non-root buses collapse all pins mostly to one IRQ; invalid root-bus slots fall back to `evt2irq(0x240)` after logging.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-snapgear.c`
Purpose: slot-to-IRQ routing for SnapGear boards. Key symbol: `pcibios_map_platform_irq()` with explicit slot cases and debug print. Integration role: board-specific routing helper only.

## `sources/bpf-next/arch/sh/drivers/pci/fixups-titan.c`
Purpose: Titan board IRQ routing. Key symbols: `titan_irq_tab`, `pcibios_map_platform_irq()`. Risks/study notes: uses slot as direct array index; validity depends on caller/platform layout.

## `sources/bpf-next/arch/sh/drivers/pci/ops-dreamcast.c`
Purpose: PCI config-space read/write ops for the Dreamcast GAPSPCI bridge. Key symbols: `gapspci_config_access()`, `gapspci_read()`, `gapspci_write()`, `gapspci_pci_ops`. Dependencies/integration: only supports bus 0, devfn 0, matching the one-device Broadband Adapter model. Risks/study notes: intentionally rejects any multi-device/type-1 scenario.

## `sources/bpf-next/arch/sh/drivers/pci/ops-sh4.c`
Purpose: generic SH-4/SH-4A type-1 config-space accessor implementation. Key symbols: `CONFIG_CMD`, `sh4_pci_read()`, `sh4_pci_write()`, `sh4_pci_ops`, weak `pci_fixup_pcic()`. Dependencies/integration: serialized by global `pci_config_lock` and uses `SH4_PCIPAR/PCIPDR` indirection. Risks/study notes: write path performs read-modify-write for 8/16-bit accesses because hardware only exposes 32-bit config data.

## `sources/bpf-next/arch/sh/drivers/pci/ops-sh7786.c`
Purpose: PCIe config-space accessor implementation for the SH7786 controller. Key symbols: `sh7786_pcie_config_access()`, `sh7786_pcie_read()`, `sh7786_pcie_write()`, `sh7786_pci_ops`. Dependencies/integration: understands SH7786’s PAR/PDR path and special-cases root-complex self-enumeration via direct register accesses. Risks/study notes: root bus permits only dev 0/1 semantics here; error detection is tied to controller-specific status bits and completer-abort behavior.

## `sources/bpf-next/arch/sh/drivers/pci/pci-dreamcast.c`
Purpose: host-controller registration and low-level bring-up for the Dreamcast GAPSPCI bridge. Key symbols: `gapspci_resources`, `dreamcast_pci_controller`, `gapspci_init()`. Dependencies/integration: validates a 16-byte bridge signature, pokes undocumented bridge registers, presets BBA config space, then calls `register_pci_controller()`. Risks/study notes: heavily magic-number driven and explicitly notes missing documentation.

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh4.h`
Purpose: shared SH4 PCI register definitions, bitfields, helper accessors, and backend declarations for SH7751/SH7780 families. Key symbols: `SH4_PCICR`, `SH4_PCIINT*`, `SH4_PCIAINT*`, `pci_write_reg()`, `pci_read_reg()`, `sh4_pci_ops`, `pci_fixup_pcic()`. Integration role: common ABI layer used by host controllers and board fixups. Study note: many later files program these registers directly through this header.

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh7751.c`
Purpose: low-level host-controller init for SH7751/SH7751R PCI. Key symbols: `__area_sdram_check()`, controller/resource structs, `sh7751_pci_map`, `sh7751_pci_init()`. Dependencies/integration: validates PCI ID, mirrors BSC timing into PCIC, configures local memory/IO windows, calls weak/board `pci_fixup_pcic()`, then registers the controller. Risks/study notes: only one local SDRAM window is modeled here and init aborts if the chosen CS area is not 32-bit SDRAM.

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh7751.h`
Purpose: constant/register definition header for SH7751 PCI and BSC programming. Key symbols: vendor/device IDs, memory/IO window bases, PCICONF register fields, BCR/WCR/MCR addresses, CS base constants. Integration role: consumed by SH7751 host init and board fixups. Study note: defines both PCI config-space bits and CPU-side memory controller registers in one place.

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh7780.c`
Purpose: low-level PCI host-controller init and error IRQ handling for SH7780/SH7785/SH7763 family. Key symbols: resource table, `sh7780_pci_controller`, error descriptor arrays, `sh7780_pci_err_irq()`, `sh7780_pci_serr_irq()`, `sh7780_pci_setup_irqs()`, `sh7780_pci66_init()`, `sh7780_pci_init()`. Dependencies/integration: uses generic common helpers, SH4 register defs, memory layout globals, and `register_pci_controller()`. Risks/study notes: resource windows are pruned in 29-bit mode for 32-bit-only memory apertures; init order matters because IRQs are live before final bus registration.

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh7780.h`
Purpose: SH7780-specific register definitions layered on the SH4 PCI core. Key symbols: `PCIECR`, `SH7780_PCIMBR/PCIMBMR`, snoop-control registers, config-space base constants. Integration role: used by `pci-sh7780.c` and shared SH4 code paths.

## `sources/bpf-next/arch/sh/drivers/pci/pci.c`
Purpose: SH architecture PCI core: controller registration, root-bus scanning, resource alignment, error-status reporting, and I/O-port mapping. Key symbols: controller list (`hose_head`), `register_pci_controller()`, `pcibios_scanbus()`, `pci_config_lock`, `pcibios_init()`, `pcibios_report_status()`, `__pci_ioport_map()`. Dependencies/integration: bridges SH `pci_channel` objects into generic PCI host bridges. Risks/study notes: `register_pci_controller()` requests global resources before scan and only shallowly unwinds on conflict; multi-domain safety depends on correct `io_map_base` setup.

## `sources/bpf-next/arch/sh/drivers/pci/pcie-sh7786.c`
Purpose: multi-port SH7786 PCIe host-controller bring-up including clocks, PHY programming, address windows, async per-port init, and DMA offset fixups. Key symbols: `sh7786_pcie_port`, resource tables, `sh7786_pci_channels`, `phy_write_reg()`, `pcie_clk_init()`, `phy_init()`, `pcie_init()`, `pcibios_bus_add_device()`, `sh7786_pcie_init()`. Dependencies/integration: uses SH clocks, async init, mode pins, PCIe register header, and generic PCI controller registration. Risks/study notes: many hard-coded PHY magic values and timeout polls; ports are initialized asynchronously but synchronized before registration to preserve ordering; some resource windows are disabled dynamically based on `MMSELR` and 29-bit mode.

## `sources/bpf-next/arch/sh/drivers/pci/pcie-sh7786.h`
Purpose: exhaustive SH7786 PCIe register/bitfield map plus `pci_{read,write}_reg()` helpers. Key symbols: config/PHY/interrupt/window register macros, bit masks like `MASK_INT_TX_CTRL`, `PCIEDLINTENR_DLL_ACT_ENABLE`, `PCI_REG(x)`. Integration role: hardware contract for both PCIe config ops and controller bring-up. Study note: this file encodes most controller ABI details; many macros are revision-annotated comments rather than abstracted helpers.

## `sources/bpf-next/arch/sh/drivers/platform_early.c`
Purpose: early-platform framework for SH, allowing selected platform devices/drivers to match and probe before the full driver core is ready. Key symbols: early driver/device lists, `sh_early_platform_driver_register()`, `sh_early_platform_add_devices()`, `sh_early_platform_driver_register_all()`, `sh_early_platform_driver_probe()`, `early_platform_cleanup()`. Dependencies/integration: reimplements simplified platform matching and PM early init around `struct sh_early_platform_driver`. Risks/study notes: matching/probing order is list-based and command-line-influenced; uses `devres_head` temporarily as a private list link, so cleanup is mandatory.

## `sources/bpf-next/arch/sh/drivers/push-switch.c`
Purpose: generic push-switch platform driver exposing switch identity via sysfs and debounced change events via uevents. Key symbols: `switch_show`, `switch_timer`, `switch_work_handler`, `switch_drv_probe/remove`, `struct push_switch`. Dependencies/integration: relies on platform-provided IRQ, flags, handler, and name in `push_switch_platform_info`. Risks/study notes: actual interrupt behavior is delegated to the board-supplied IRQ handler; this file mainly manages deferred debounce/work and lifecycle.

## `sources/bpf-next/arch/sh/include/asm/Kbuild`
Purpose: arch header-generation/build metadata. Key config: generates `syscall_table.h` and aliases several headers (`kvm_para.h`, `mcs_spinlock.h`, `parport.h`, `text-patching.h`) to generic versions. Integration role: influences exported UAPI/internal header set for SH builds.

## `sources/bpf-next/arch/sh/include/asm/adc.h`
Purpose: minimal ADC interface declaration for SH. Key symbols: includes `<cpu/adc.h>` and declares `adc_single(unsigned int channel)`. Integration role: CPU-specific ADC register details live below this wrapper.

## `sources/bpf-next/arch/sh/include/asm/addrspace.h`
Purpose: SH address-space/segment helper header. Key symbols: `PXSEG`, `P1SEGADDR/P2SEGADDR/P3SEGADDR/P4SEGADDR`, `IS_29BIT`, `P3_ADDR_MAX`. Dependencies/integration: builds on `<cpu/addrspace.h>` and `CONFIG_29BIT`/store-queue config. Risks/study notes: segment-casting helpers intentionally `BUG()` in non-29-bit builds.

## `sources/bpf-next/arch/sh/include/asm/alignment.h`
Purpose: declarations and policy bits for unaligned-access accounting/fixups. Key symbols: `inc_unaligned_*()` hooks, `UM_WARN/UM_FIXUP/UM_SIGNAL`, `unaligned_user_action()`, `unaligned_fixups_notify()`. Integration role: trap/exception code can record and policy-handle alignment faults.

## `sources/bpf-next/arch/sh/include/asm/asm-offsets.h`
Purpose: simple forwarding include to generated offset definitions. Integration role: assembly sources pull struct offsets from `generated/asm-offsets.h`.

## `sources/bpf-next/arch/sh/include/asm/atomic-grb.h`
Purpose: GUSA-rb implementation of SH atomic ops using special restartable sequences around loads/stores. Key symbols: macro-generated `arch_atomic_{add,sub,and,or,xor}` plus return/fetch variants. Dependencies/integration: selected by `CONFIG_GUSA_RB`. Risks/study notes: correctness depends on the unusual r15-based GUSA protocol; no explicit barrier beyond the sequence semantics is added here.

## `sources/bpf-next/arch/sh/include/asm/atomic-irq.h`
Purpose: fallback atomic ops implemented by disabling local IRQs. Key symbols: macro-generated add/sub/and/or/xor ops and fetch/return forms. Dependencies/integration: used when neither GUSA nor SH4A LLSC is selected. Risks/study notes: atomicity is only local-CPU interrupt exclusion, so scalability differs sharply from LLSC/CAS paths.

## `sources/bpf-next/arch/sh/include/asm/atomic-llsc.h`
Purpose: SH-4A atomic ops using `movli.l`/`movco.l` loops. Key symbols: macro-generated `arch_atomic_*` operations with `synco` on return/fetch variants. Dependencies/integration: chosen for `CONFIG_CPU_SH4A`. Study note: comments point out return-value variants are essentially free on this ISA because result lives in the required register already.

## `sources/bpf-next/arch/sh/include/asm/atomic.h`
Purpose: top-level atomic-op selector for SH. Key symbols: `arch_atomic_read/set` plus backend inclusion choice among generic, GUSA, LLSC, or IRQ-disabled implementations. Integration role: architecture dispatch point based on CPU/Kconfig.

## `sources/bpf-next/arch/sh/include/asm/barrier.h`
Purpose: memory/control barrier definitions for SH. Key symbols: `mb/rmb/wmb`, `ctrl_barrier()`, optional J2 SMP `__smp_mb`, `__smp_store_mb`. Dependencies/integration: includes cache instruction helpers for SH4A and generic barrier fallbacks. Risks/study notes: `ctrl_barrier()` semantics differ materially by CPU generation: `icbi` on SH4A versus eight `nop`s on older cores.

## `sources/bpf-next/arch/sh/include/asm/bitops-cas.h`
Purpose: bit operations implemented via `cas.l` compare-and-swap loops, plus non-atomic generic helpers. Key symbols: `__bo_cas()`, `set_bit`, `clear_bit`, `change_bit`, `test_and_*`. Dependencies/integration: used for J2 SMP CAS-capable systems. Study note: operates on 32-bit words only and adjusts base pointer by `nr >> 5`.

## `sources/bpf-next/arch/sh/include/asm/bitops-grb.h`
Purpose: GUSA-rb implementation of atomic bit operations. Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_*` implemented with the same special r15/r0 sequence style as `atomic-grb.h`. Risks/study notes: relies on restartable sequence semantics instead of locks/LLSC; includes generic non-atomic helpers afterward.

## `sources/bpf-next/arch/sh/include/asm/bitops-llsc.h`
Purpose: SH-4A bit operations built on `movli.l`/`movco.l`. Key symbols: `set_bit`, `clear_bit`, `change_bit`, `test_and_*`. Dependencies/integration: selected by `bitops.h` for SH4A. Study note: clear/change test variants add `synco` after success.

## `sources/bpf-next/arch/sh/include/asm/bitops-op32.h`
Purpose: SH-2A optimized non-atomic bitops using byte-granular `bset.b/bclr.b/bxor.b` when bit numbers are compile-time constants. Key symbols: `BYTE_NUMBER`, `BYTE_OFFSET`, `arch___set/clear/change_bit`, `arch___test_and_*`. Dependencies/integration: paired with generic atomic bitops in SH2A builds. Risks/study notes: constant and non-constant paths differ significantly; endian-specific byte swizzling is encoded here.

## `sources/bpf-next/arch/sh/include/asm/bitops.h`
Purpose: top-level SH bitops selector plus local `ffz`/`__ffs` implementations. Key symbols: backend includes chosen by CPU config, inline `ffz()` and `__ffs()`, generic helpers includes. Integration role: central bitops ABI for the architecture. Study note: backend choice mirrors atomic/cmpxchg strategy selection.

## `sources/bpf-next/arch/sh/include/asm/bl_bit.h`
Purpose: wrapper include for BL-bit helpers. Integration role: currently forwards directly to `bl_bit_32.h`.

## `sources/bpf-next/arch/sh/include/asm/bl_bit_32.h`
Purpose: helpers to set/clear the BL interrupt-mask bit in `sr`. Key symbols: `set_bl_bit()`, `clear_bl_bit()`. Dependencies/integration: inline assembly manipulating the status register directly. Risks/study notes: these are privileged, architecture-specific control-register writes with only memory clobbers for ordering.

## `sources/bpf-next/arch/sh/include/asm/bug.h`
Purpose: SH BUG/WARN trap emission and bug-table encoding. Key symbols: `TRAPA_BUG_OPCODE`, `_EMIT_BUG_ENTRY`, `BUG()`, `WARN_ON()`, `UNWINDER_BUG()`, `die*()` declarations. Dependencies/integration: uses `trapa #0x3e` plus `__bug_table` section entries, with verbose/non-verbose layouts. Risks/study notes: file/line encoding format depends on `CONFIG_DEBUG_BUGVERBOSE`; unwinder-specific bug flag is distinguished in-table.

## `sources/bpf-next/arch/sh/include/asm/cache.h`
Purpose: cache geometry/type definitions and SH cache metadata struct. Key symbols: `L1_CACHE_BYTES`, `ARCH_DMA_MINALIGN`, `__read_mostly`, `struct cache_info`. Integration role: consumers use this for alignment and low-level cache management. Study note: DMA min alignment is explicitly tied to L1 line size.

## `sources/bpf-next/arch/sh/include/asm/cache_insns.h`
Purpose: wrapper include for cache instruction helpers. Integration role: forwards to `cache_insns_32.h`.

## `sources/bpf-next/arch/sh/include/asm/cache_insns_32.h`
Purpose: inline cache maintenance instruction wrappers and register-alignment helper. Key symbols: `__icbi`, `__ocbp`, `__ocbi`, `__ocbwb`, `register_align()`. Dependencies/integration: `__icbi` degrades to `mb()` off SH4A. Study note: many barrier/cache macros elsewhere rely on these definitions.

## `sources/bpf-next/arch/sh/include/asm/cacheflush.h`
Purpose: declarations and wrappers for SH cache flush operations, alias handling, coherent mappings, and page-copy helpers. Key symbols: local flush function pointers, `flush_cache_*`, `flush_icache_*`, `flush_anon_page()`, `flush_kernel_vmap_range()`, `kmap_coherent()`, `sh_cacheop_vaddr()`. Dependencies/integration: ties MM/cache code to CPU-specific implementations and boot CPU cache geometry. Risks/study notes: several APIs are indirect through function pointers set elsewhere; alias-sensitive behavior depends on `boot_cpu_data.dcache.n_aliases`.

## `sources/bpf-next/arch/sh/include/asm/cachetype.h`
Purpose: trivial cache-type declaration. Key symbol: `cpu_dcache_is_aliasing()` always returns `true`. Integration role: informs generic MM/cache code that SH should be treated as aliasing.

## `sources/bpf-next/arch/sh/include/asm/checksum.h`
Purpose: wrapper include for 32-bit checksum implementation. Integration role: exposes `checksum_32.h` as the public arch header.

## `sources/bpf-next/arch/sh/include/asm/checksum_32.h`
Purpose: SH checksum/copy primitives for IP/TCP/UDP and IPv6. Key symbols: `csum_partial`, `csum_partial_copy_generic`, `csum_fold`, `ip_fast_csum`, `csum_tcpudp_nofold`, `csum_ipv6_magic`, copy-and-checksum helpers. Dependencies/integration: uses inline assembly and `access_ok()` to optimize kernel/user copies. Risks/study notes: comments stress alignment expectations; user-copy variants return 0 on failed `access_ok()` rather than an errno.

## `sources/bpf-next/arch/sh/include/asm/clock.h`
Purpose: SH clock-init interface declarations. Key symbols: deprecated `arch_init_clk_ops()`, `arch_clk_init()`, `cpg_clk_init()`, `clk_init()`. Integration role: bridge between arch code and SH clock framework.

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-cas.h`
Purpose: CAS-based `cmpxchg`/`xchg` implementation for CAS-capable SH variants. Key symbols: `__cmpxchg_u32()`, `xchg_u32()`, inclusion of `cmpxchg-xchg.h` for 8/16-bit emulation. Integration role: backend selected by `cmpxchg.h` on J2 SMP.

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-grb.h`
Purpose: GUSA-rb `xchg`/`cmpxchg` implementation. Key symbols: `xchg_u32/u16/u8`, `__cmpxchg_u32()`. Dependencies/integration: restartable-sequence style like other GRB backends. Risks/study notes: 8/16-bit exchange is direct here rather than cmpxchg-emulated.

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-irq.h`
Purpose: fallback `xchg`/`cmpxchg` implementation by disabling local IRQs. Key symbols: `xchg_u32/u16/u8`, `__cmpxchg_u32()`. Integration role: used on non-LLSC/non-GUSA/non-CAS systems. Study note: barrier semantics come from interrupt save/restore path.

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-llsc.h`
Purpose: SH-4A `xchg`/`cmpxchg` using `movli.l`/`movco.l`. Key symbols: `xchg_u32()`, `__cmpxchg_u32()`, plus included small-width emulation. Integration role: preferred backend on SH4A. Study note: both operations end with `synco`.

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-xchg.h`
Purpose: generic 8/16-bit `xchg` emulation layered on a 32-bit `__cmpxchg_u32()`. Key symbols: `__xchg_cmpxchg()`, `xchg_u16()`, `xchg_u8()`. Risks/study notes: computes byte/bit offsets with endian handling and loops until a 32-bit cmpxchg succeeds.

## `sources/bpf-next/arch/sh/include/asm/cmpxchg.h`
Purpose: top-level cmpxchg/xchg selector and type-dispatch wrapper for SH. Key symbols: backend includes, `__arch_xchg`, `arch_xchg`, `__cmpxchg()`, `arch_cmpxchg`, `arch_cmpxchg_local`. Dependencies/integration: falls back to `cmpxchg_emu_u8` for 1-byte cmpxchg and rejects unsupported sizes via linker-failure stubs. Risks/study notes: only 1-byte and 4-byte cmpxchg are implemented in `__cmpxchg()` here.

## `sources/bpf-next/arch/sh/include/asm/device.h`
Purpose: arch-specific device helpers. Key symbols: `platform_resource_setup_memory()`, `plat_early_device_setup()`. Integration role: extends generic device support with SH platform helpers.

## `sources/bpf-next/arch/sh/include/asm/dma-register.h`
Purpose: shared register/bitfield definitions for legacy SH DMA code and dmaengine-related code. Key symbols: register offsets `SAR/DAR/TCR/CHCR/DMAOR`, DMAOR flags, addressing/request mode bits, `CHCR_DE/TE/IE`. Integration role: hardware contract used by `dma-sh.c` and potentially other DMA code. Study note: transmit-size encoding macro inputs referenced elsewhere are expected from CPU-specific headers, while common mode bits live here.
