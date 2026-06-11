## `sources/bpf-next/arch/mips/boot/elf2ecoff.c`
- Purpose: standalone host tool that converts a 32-bit ELF kernel image into stripped ECOFF for MIPS boot firmware that only understands ECOFF.
- Important symbols: `copy()` streams segment bytes; `combine()` merges contiguous text/data/bss ranges; `saveRead()` loads ELF header tables; `convert_*()` byte-swaps ELF/ECOFF structs when host endianness differs; `main()` validates loadable program headers, synthesizes ECOFF file/a.out/section headers, copies PT_LOAD segments, and appends 4 KiB PROM padding.
- Dependencies/integration: uses libc, `<elf.h>`, `<netinet/in.h>` for `ntohs()`, and local `ecoff.h` macros like `OMAGIC`, `N_TXTOFF`, `N_DATOFF`, `MIPSEBMAGIC`; sits in the MIPS boot image generation path.
- Risks/study notes: only supports simple contiguous PT_LOAD layouts; ignores symbols/relocs; aborts on unsupported program headers, large inter-segment gaps, or non-monotonic section ordering; endian handling is manual and only for 32-bit ELF/ECOFF structures.

## `sources/bpf-next/arch/mips/boot/tools/Makefile`
- Purpose: Kbuild fragment for host-side boot tools, building the `relocs` utility from split 32/64-bit object files plus a main program.
- Important configuration: `hostprogs += relocs`; `relocs-objs += relocs_32.o relocs_64.o relocs_main.o`; explicit phony target delegates to `$(obj)/relocs`.
- Integration: ties the relocation-table generator into the kernel host-tools build for MIPS boot artifacts.
- Risks/study notes: no feature logic here; dual object split implies the common implementation is compiled twice with different ELF width macros.

## `sources/bpf-next/arch/mips/boot/tools/relocs.c`
- Purpose: shared implementation for extracting MIPS kernel relocations from ELF32/ELF64 `vmlinux`, encoding them into a compact relocation table, optionally emitting assembly/raw binary, and optionally deleting relocation section payloads from the ELF.
- Important symbols: `struct section` caches decoded section/symbol/relocation/string tables; `read_ehdr()/read_shdrs()/read_strtabs()/read_symtabs()/read_relocs()` fully parse ELF metadata with endian conversion; `walk_relocs()` iterates allocatable relocation sections excluding `__ex_table`; `do_reloc()` filters supported MIPS relocation types and records relocatable offsets via `add_reloc()`; `emit_relocs()` writes table entries into `.data.reloc` and checks reserved size.
- Dependencies/integration: parameterized by macros from `relocs_32.c` / `relocs_64.c` (`ELF_BITS`, `SHT_REL_TYPE`, `ELF_R_*` accessors, machine/class values); uses regex filtering from `relocs.h`; writes relocation entries expected by the MIPS self-relocating boot path.
- Risks: strong assumptions about section presence (`.text`, `.data.reloc`, `SHT_SYMTAB`/`SHT_STRTAB` linkage); relocation encoding stores offset>>2 in 24 bits, so kernel image size is capped; unsupported relocation kinds are fatal; `remove_relocs()` mutates the ELF in place.
- Study notes: 64-bit MIPS uses custom `Elf64_Mips_Rela` field extraction, because only the symbol-index portion is endian-converted; regex skip list currently only suppresses `__crc_` symbols.

## `sources/bpf-next/arch/mips/boot/tools/relocs.h`
- Purpose: common host-tool header for relocation extraction code.
- Important symbols/configuration: declares `die()`, `process_32()`, `process_64()`, `ARRAY_SIZE`, and compatibility `R_MIPS_PC21_S2`, `R_MIPS_PC26_S2`, `R_MIPS_PC32` definitions for older libc environments.
- Dependencies: pulls in stdio/stdlib/string/errno, ELF headers, byteswap/endian helpers, and POSIX regex support.
- Integration role: provides portable constants so the host tool builds even when the system toolchain headers lag recent MIPS relocation definitions.
- Risks/study notes: host-build portability is a primary concern; comments explicitly call out glibc vs musl differences.

## `sources/bpf-next/arch/mips/boot/tools/relocs_32.c`
- Purpose: 32-bit instantiation of the shared relocation extractor.
- Important symbols/configuration: sets `ELF_BITS 32`, `ELF_MACHINE EM_MIPS`, `SHT_REL_TYPE SHT_REL`, `Elf_Rel ElfW(Rel)`, ELF32 access macros, then includes `relocs.c`.
- Integration: produces `process_32()` from the shared implementation for ELFCLASS32 MIPS kernels.
- Risks/study notes: inclusion-based code generation means bugs in `relocs.c` affect both variants; 32-bit path expects REL, not RELA.

## `sources/bpf-next/arch/mips/boot/tools/relocs_64.c`
- Purpose: 64-bit instantiation of the shared relocation extractor for MIPS64 ELF.
- Important symbols/configuration: sets `ELF_BITS 64`, `SHT_REL_TYPE SHT_RELA`, `Elf_Rel Elf64_Rela`; defines `Elf64_Mips_Rela` union and custom `ELF_R_SYM`/`ELF_R_TYPE` accessors for MIPS64 packed relocation info.
- Integration: produces `process_64()` for ELFCLASS64 kernels while reusing the common parser/encoder logic.
- Risks/study notes: the packed MIPS64 relocation format is a special ABI point here; only the primary relocation type is surfaced through `ELF_R_TYPE`.

## `sources/bpf-next/arch/mips/boot/tools/relocs_main.c`
- Purpose: CLI front-end for the `relocs` host tool.
- Important symbols: `die()` prints to stderr and exits; `usage()` advertises `--reloc-info|--text|--bin|--keep`; `main()` parses flags, opens `vmlinux` read/write, sniffs `EI_CLASS`, and dispatches to `process_32()` or `process_64()`.
- Dependencies/integration: depends on `relocs.h` and the two width-specific backends; mutates the input ELF unless `--keep` is used.
- Risks/study notes: any non-64-bit ELF is routed to the 32-bit handler without extra machine-class probing here; file is opened `r+`, so default behavior is destructive.

## `sources/bpf-next/arch/mips/cavium-octeon/Kconfig`
- Purpose: configuration surface for Cavium Octeon-specific CPU/cache/runtime options and one optional module.
- Important configuration: errata toggle `CAVIUM_CN63XXP1`; cache reservation `CAVIUM_OCTEON_CVMSEG_SIZE`; L2 lock feature family `CAVIUM_OCTEON_LOCK_L2*`; `CAVIUM_RESERVE32` reserved shared-memory size; `OCTEON_ILM` tristate module.
- Integration: gates behavior in low-level Octeon platform code and build composition under `arch/mips/cavium-octeon/`.
- Risks/study notes: several options trade performance for errata/workarounds or cache capacity; `CAVIUM_RESERVE32` feeds shared-memory/DMA assumptions visible elsewhere.

## `sources/bpf-next/arch/mips/cavium-octeon/Makefile`
- Purpose: Kbuild list for Octeon platform objects.
- Important configuration: always builds core platform files plus `executive/`; conditionally adds `flash_setup.o`, `smp.o`, `oct_ilm.o` via `CONFIG_MTD`, `CONFIG_SMP`, `CONFIG_OCTEON_ILM`.
- Integration: assembles the Octeon architecture support stack and embedded executive library into the MIPS kernel.
- Risks/study notes: the `executive/` subtree is a large dependency hub for networking/cache/bootmem helpers.

## `sources/bpf-next/arch/mips/cavium-octeon/cpu.c`
- Purpose: installs an Octeon-specific COP2 exception notifier that restores per-thread COP2 state on CU2 exceptions.
- Important symbols: `cnmips_cu2_call()` handles `CU2_EXCEPTION` by enabling `ST0_CU2`, restoring `current->thread.cp2` with interrupts masked, and returning `NOTIFY_BAD` to suppress default signal handling; `cnmips_cu2_setup()` registers via `cu2_notifier`; `early_initcall`.
- Dependencies/integration: relies on MIPS thread-status macros, CP0 status accessors, and `octeon_cop2_restore()`.
- Risks/study notes: very low-level exception path; correctness depends on precise interrupt/state ordering and kernel stack status manipulation.

## `sources/bpf-next/arch/mips/cavium-octeon/csrc-octeon.c`
- Purpose: Octeon clocksource, delay, and synchronized counter setup.
- Important symbols: `octeon_setup_delays()` computes `preset_lpj`, `octeon_udelay_factor`, `octeon_ndelay_factor`, and clock ratio fields `rdiv/sdiv/f`; `octeon_init_cvmcount()` synchronizes per-core `cvmcount` to a shared hardware clock; `clocksource_mips` and `sched_clock()` expose the counter; `__udelay/__ndelay/__delay/octeon_io_clk_delay` busy-wait against `cvmcount`.
- Dependencies/integration: uses Octeon CSR definitions for boot/clock counters and exports delay helpers for the rest of the kernel.
- Risks: inline MIPS64 multiply/high-half arithmetic is architecture-specific; delay correctness depends on CPU/I/O clock ratio setup and model detection; busy-wait loops assume monotonic `cvmcount`.
- Study notes: CPU type branches matter: OCTEON2 reads `CVMX_MIO_RST_BOOT`, OCTEON3 reads `CVMX_RST_BOOT`.

## `sources/bpf-next/arch/mips/cavium-octeon/dma-octeon.c`
- Purpose: platform DMA address translation and SWIOTLB sizing for Octeon, especially around PCI/PCIe BAR windows and memory holes.
- Important symbols: multiple `octeon_*_phys_to_dma()` / `dma_to_phys()` strategies (`gen1`, `gen2`, `big`, `small`) selected by `octeon_pci_dma_init()` from `octeon_dma_bar_type`; exported `phys_to_dma()` / `dma_to_phys()` dispatch to PCI-specific ops; `plat_swiotlb_setup()` sizes and initializes SWIOTLB based on memory ranges, BAR limitations, and OHCI 32-bit constraints.
- Dependencies/integration: depends on Octeon PCI BAR constants/globals, memory-range iteration, SWIOTLB, and generic DMA-direct interfaces.
- Risks: translation rules are heavily address-range based and model-sensitive; incorrect BAR mode selection would break DMA; SWIOTLB sizing logic assumes specific hole semantics and may under/over-provision bounce buffers.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/Makefile`
- Purpose: Kbuild list for the embedded Octeon executive support library.
- Important configuration: compiles bootmem/L2/sysinfo/model, packet I/O helpers, command queues, boot vector, and interrupt support objects.
- Integration: this subtree supplies most of the low-level Cavium SDK-derived runtime used by the Octeon platform code.
- Risks/study notes: broad cross-file coupling; many later files depend on headers and globals from this subtree.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-boot-vector.c`
- Purpose: programs the Octeon boot/reset vector and allocates a per-core reset-target table.
- Important symbols: `_cvmx_bootvector_data[16]` embeds the reset handler instruction stream and metadata; `cvmx_boot_vector_init()` writes the vector words into boot-location CSRs, patching out KScratch use on older chips and installing the vector-table pointer; `cvmx_boot_vector_get()` allocates/returns the named boot-vector table via bootmem.
- Dependencies/integration: depends on `cvmx_bootmem_alloc_named_range_once()`, physical-address conversion, boot-location CSRs, and exported `struct cvmx_boot_vector_element`.
- Risks/study notes: instruction words are ABI/hardware-critical binary data; comments include a disassembly that is the best guide for auditing behavior.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-bootmem.c`
- Purpose: boot-time physical memory allocator and named-block registry derived from the Octeon SDK.
- Important symbols: `cvmx_bootmem_desc` global descriptor; raw field access helpers for potentially remotely-addressed descriptors; `cvmx_bootmem_phy_alloc()` first-fit allocator over a linked free list; `__cvmx_bootmem_phy_free()` coalescing free; named-block helpers `cvmx_bootmem_phy_named_block_find/alloc/free`; `cvmx_bootmem_alloc_named_range_once()` implements one-time named initialization.
- Dependencies/integration: depends on Octeon physical memory access helpers, spinlocks, and descriptor ABI from `cvmx-bootmem.h`; serves as backing allocator for command queues, boot vectors, and other executive structures.
- Risks: shared-structure version checks are limited to major version 3; free-list manipulation is manual and easy to corrupt; some APIs bypass locking with flags, so call discipline matters.
- Study notes: Linux 64-bit path maps descriptors through `cvmx_phys_to_ptr`; many comments discuss ABI/runtime combinations explicitly.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-cmd-queue.c`
- Purpose: manages hardware command queues backed by FPA buffers and bootmem state.
- Important symbols: global `__cvmx_cmd_queue_state_ptr`; `__cvmx_cmd_queue_init_state_ptr()` allocates/fetches shared queue state, preferring reserved 32-bit memory if configured; `cvmx_cmd_queue_initialize()` validates parameters, allocates the initial FPA buffer, and seeds queue state; `cvmx_cmd_queue_shutdown()`, `cvmx_cmd_queue_length()`, and `cvmx_cmd_queue_buffer()` provide teardown/query/raw access.
- Dependencies/integration: depends on bootmem named blocks, FPA enablement/allocation, PKO/NPEI register layouts, and config `CONFIG_CAVIUM_RESERVE32`.
- Risks: shared-memory reuse means mismatched initialization parameters are fatal; queue length support is only partially implemented by queue type; hardware must be stopped before shutdown or buffers may be freed while active.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-board.c`
- Purpose: board-specific policy layer for port PHY mapping, fallback link detection, interface port-count overrides, and USB clock type.
- Important symbols: `cvmx_helper_board_get_mii_address()` large board-type switch; `__cvmx_helper_board_link_get()` deprecated/non-DT link discovery using simulator defaults or in-band RGMII status; `__cvmx_helper_board_interface_probe()` trims supported ports for certain boards; `__cvmx_helper_board_usb_get_clock_type()` maps board type to clock source.
- Dependencies/integration: driven by `cvmx_sysinfo_get()->board_type`; called by generic helper code for probe/link handling.
- Risks: hard-coded board tables can drift from real hardware; fallback link logic warns that DT should replace it; unsupported board types degrade to `-1` or down links with debug output.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-errata.c`
- Purpose: implements a specific Octeon erratum workaround for QLM second-order CDR.
- Important symbols: `__cvmx_helper_errata_qlm_disable_2nd_order_cdr()` initializes QLM JTAG, shifts a 1072-bit pattern across four lanes, and updates the chain.
- Dependencies/integration: depends on JTAG helper routines; invoked from generic helper initialization for CN52XX pass 1.
- Risks/study notes: explicitly warns that these routines are chip-damaging if misused; bitfield positions in comments are the core audit artifact.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-jtag.c`
- Purpose: low-level QLM JTAG programming helpers used for errata workarounds and lane programming.
- Important symbols: `cvmx_helper_qlm_jtag_init()` programs JTAG clock division and bypass masks; `cvmx_helper_qlm_jtag_shift()` shifts 1-32 bits and polls completion; `cvmx_helper_qlm_jtag_shift_zeros()` batches zero shifts; `cvmx_helper_qlm_jtag_update()` commits the loaded chain.
- Dependencies/integration: uses CIU QLM JTAG CSR definitions and `cvmx_sysinfo_get()->cpu_clock_hz`.
- Risks: direct hardware programming path; model-specific select/bypass behavior for CN52XX and CN56XX pass1; polling loops assume CSR completion.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-loop.c`
- Purpose: probe/enable support for Octeon loopback interfaces.
- Important symbols: `__cvmx_helper_loop_probe()` assumes 4 ports, disables min/max length checking per port, and disables FCS stripping; `__cvmx_helper_loop_enable()` is a no-op.
- Dependencies/integration: called by generic helper probe/enable dispatch for `CVMX_HELPER_INTERFACE_MODE_LOOP`.
- Risks/study notes: hard-coded four-port assumption; intentionally permissive RX validation because looped packets may violate normal Ethernet length/FCS expectations.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-npi.c`
- Purpose: probe/enable support for NPI packet interfaces.
- Important symbols: `__cvmx_helper_npi_probe()` returns 4 ports only on certain models/passes and only when `CVMX_PKO_QUEUES_PER_PORT_PCI > 0`; `__cvmx_helper_npi_enable()` disables frame length error checks on non-CN3XXX/CN58XX models.
- Dependencies/integration: used by generic interface helpers when mode is NPI.
- Risks/study notes: packet-engine existence is pass-sensitive; enable path assumes the remote host controls actual traffic enablement.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-rgmii.c`
- Purpose: RGMII/GMII/MII probe, enable, internal loopback, link read, and link reconfiguration.
- Important symbols: `__cvmx_helper_rgmii_probe()` derives port count from `GMXX_INF_MODE` and model; `cvmx_helper_rgmii_internal_loopback()` forces a port into internal loopback; `__cvmx_helper_rgmii_enable()` configures ASX/GMX clocks, pause timing, errata workarounds, and enables ports/interrupts; `__cvmx_helper_rgmii_link_get()` and `_link_set()` bridge board-level link info into GMX/PKO/ASX state updates.
- Dependencies/integration: heavy use of GMX/ASX/PKO/NPI debug CSRs and generic helper callbacks like `__cvmx_helper_setup_gmx()`, `__cvmx_interrupt_*`.
- Risks: link reconfiguration is intrusive, temporarily disabling RX, PKO queues, and backpressure; numerous model/pass-specific branches and an explicit GMX lockup risk if idle polling fails; simulator path short-circuits real behavior.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-sgmii.c`
- Purpose: SGMII/1000BASE-X hardware bring-up and runtime link management.
- Important symbols: one-time init `__cvmx_helper_sgmii_hardware_init_one_time()` programs PCS timers and advertisements; `__cvmx_helper_sgmii_hardware_init_link()` resets PCS and waits for autoneg; `__cvmx_helper_sgmii_hardware_init_link_speed()` maps negotiated speed/duplex into PCS/GMX config; probe/enumerate/enable/link_get/link_set form the generic interface hooks.
- Dependencies/integration: depends on PCS/GMX CSR families, board-level link fallback for MAC mode, and generic helper setup/interrupt helpers.
- Risks: behavior diverges between 1000BASE-X, SGMII PHY mode, and SGMII MAC mode; many timeout paths simply fail link bring-up; simulator special-casing hides real autoneg flow.
- Study notes: probe force-enables `GMXX_INF_MODE.en` up front as an erratum workaround.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-spi.c`
- Purpose: SPI4 interface enumeration, bring-up, and coarse link reporting.
- Important symbols: `__cvmx_helper_spi_enumerate()/probe()` return 10 ports for SPI4000, else 16 and enable PKO CRC insertion; `__cvmx_helper_spi_enable()` enables IPD CRC checking and starts the SPI interface; `__cvmx_helper_spi_link_get()` reports simulator/SPI4000/generic link states; `_link_set()` is intentionally a no-op.
- Dependencies/integration: depends on SPI4000 detection/helpers, PKO/PIP registers, and generic helper/interrupt code.
- Risks/study notes: generic SPI link state is mostly synthetic; configuration differs materially between SPI4000 and other devices.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-util.c`
- Purpose: shared utility functions for helper mode naming, RED setup, GMX common port configuration, and IPD-port numbering conversions.
- Important symbols: `cvmx_helper_interface_mode_to_string()`; `cvmx_helper_setup_red()` and private queue helper program IPD RED thresholds; `__cvmx_helper_setup_gmx()` sets GMX/PKO port counts and TX thresholds; `cvmx_helper_get_ipd_port()`, `_get_interface_num()`, `_get_interface_index_num()` encode fixed IPD numbering.
- Dependencies/integration: called broadly by interface-specific helper code and initialization paths.
- Risks: port-number mappings are hard-coded and central; GMX threshold logic depends on model and port count; RED setup assumes queue/page-count semantics from this hardware generation.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-xaui.c`
- Purpose: XAUI probe, enable sequence, and link management, including HiGig2 virtual-port support.
- Important symbols: `__cvmx_helper_xaui_enumerate()` returns 16 logical ports when HiGig2 TX is enabled, else 1; `__cvmx_helper_xaui_probe()` enables interface mode and maps 16 PKO ports to one XAUI endpoint for backpressure; `__cvmx_helper_xaui_enable()` performs a detailed PCS/GMX reset-and-wait sequence; `_link_get()` checks TX/RX/PCS health; `_link_set()` re-enables the interface if needed.
- Dependencies/integration: uses PCSXX/GMXX/PKO registers and generic interrupt helpers.
- Risks: bring-up is timeout-heavy and model-quirky; CN66XX/CN68XX skip a reset step due to hangs; logical port virtualization hides a single hardware endpoint behind many PKO ports.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper.c`
- Purpose: top-level Octeon packet I/O orchestration across interface detection, IPD/PIP setup, PKO setup, hardware enable, and runtime link access.
- Important symbols: `interface_port_count[]`; mode detection stack `cvmx_helper_interface_get_mode()` plus chip-specific helpers; `cvmx_helper_interface_enumerate()/probe()` dispatch to per-interface helpers; `__cvmx_helper_port_setup_ipd()`, `__cvmx_helper_interface_setup_ipd()`, `__cvmx_helper_interface_setup_pko()`, and global setup helpers configure packet classification/output; `cvmx_helper_initialize_packet_io_global()` is the main init sequence; `cvmx_helper_ipd_and_packet_input_enable()` enables data path; `cvmx_helper_link_get()/link_set()` dispatch runtime link operations.
- Dependencies/integration: central consumer of nearly every other helper file plus IPD/PIP/PKO/SPI/FPA board and errata helpers.
- Risks: dense model/pass/interface matrix with many hard-coded assumptions; the IPD pointer-alignment erratum fix constructs and loops back synthetic packets, making it especially delicate; runtime behavior depends on many `CVMX_HELPER_*` configuration macros.
- Study notes: this is the best entry point for understanding interface lifecycle and where per-interface helpers plug in.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-interrupt-decodes.c`
- Purpose: auto-generated enable helpers for GMX/PCS/SPI interrupt masks.
- Important symbols: `__cvmx_interrupt_gmxx_rxx_int_en_enable()`, `__cvmx_interrupt_pcsx_intx_en_reg_enable()`, `__cvmx_interrupt_pcsxx_int_en_reg_enable()`, `__cvmx_interrupt_spxx_int_msk_enable()`, `__cvmx_interrupt_stxx_int_msk_enable()` clear pending status then enable model-specific subsets of bits.
- Dependencies/integration: consumed by interface enable code after GMX/PCS/SPI setup.
- Risks/study notes: model-specific bit enables are largely table-like and intentionally leave noisy/normal-operation conditions masked; generated nature suggests edits should be cautious and probably source-driven elsewhere.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-interrupt-rsl.c`
- Purpose: higher-level interrupt enable helpers for ASX/GMX blocks on RSL interrupt paths.
- Important symbols: `__cvmx_interrupt_asxx_enable()` enables TX push/pop/overflow per port mask; `__cvmx_interrupt_gmxx_enable()` derives port count from interface mode/model, enables GMX TX interrupts, and delegates RX mask setup per port to `__cvmx_interrupt_gmxx_rxx_int_en_enable()`.
- Dependencies/integration: invoked by RGMII/SGMII/SPI/XAUI enable paths after port setup.
- Risks/study notes: port-count derivation duplicates mode knowledge and must stay aligned with helper probe logic.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-l2c.c`
- Purpose: Octeon L2 cache control library covering way partitioning, performance counters, line/region lock/unlock, flush, and tag inspection.
- Important symbols: partition APIs `cvmx_l2c_get/set_core_way_partition()`, `cvmx_l2c_get/set_hw_way_partition()`; perf APIs `cvmx_l2c_config_perf()` / `read_perf()`; lock/flush APIs `cvmx_l2c_lock_line()`, `lock_mem_region()`, `flush()`, `unlock_line()`, `unlock_mem_region()`, `flush_line()`; tag/introspection helpers `cvmx_l2c_get_tag()`, `cvmx_l2c_address_to_index()`, `get_num_sets()`, `get_num_assoc()`.
- Dependencies/integration: depends on Octeon CSR access, cache op macros, model detection, and an internal spinlock because some operations temporarily assign the current core as L2 debug core.
- Risks: many paths are model-specific, especially CN63XX vs earlier chips; debug-core/tag-reading sequences disable interrupts and use inline assembly/cache ops; lock/unlock semantics differ by model and return values are subtle.
- Study notes: this file is a strong ABI/hardware boundary; comments around tag layouts, aliasing, and fuse-based associativity reduction are key for understanding correctness.
