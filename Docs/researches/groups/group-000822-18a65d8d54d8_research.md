## `sources/bpf-next/arch/powerpc/kernel/module_32.c`
- Purpose: 32-bit PowerPC module loader relocation support, mainly sizing/creating `.plt` trampolines and applying ELF32 `RELA` relocations.
- Important symbols/config: `count_relocs()`, `get_plt_size()`, `module_frob_arch_sections()`, `do_plt_call()`, `apply_relocate_add()`. `CONFIG_DYNAMIC_FTRACE` reserves extra PLT space and adds `module_finalize_ftrace()` / `module_trampoline_target()`.
- Dependencies: ELF relocation types/macros (`R_PPC_REL24`, `R_PPC_ADDR16_*`), PowerPC instruction encoders (`PPC_RAW_*`), `patch_instruction()`, module section metadata, `sort()`.
- Integration role: runs during module load to locate `.plt` / `.init.plt`, resize them from relocation demand, patch branch/call sites, and create reusable out-of-range call trampolines.
- Risks: correctness depends on relocation arrays being sorted before dedup-counting; REL24 range checks are manual; PLT reuse depends on matching only the synthesized `lis`/`addi` pair; unknown relocation types hard-fail module load.
- Study notes: follow the load path `module_frob_arch_sections()` -> `get_plt_size()` -> `apply_relocate_add()`. Ftrace trampolines are just pre-created PLT entries using the same mechanism.

## `sources/bpf-next/arch/powerpc/kernel/module_64.c`
- Purpose: 64-bit PowerPC module relocation/stub handling for ELFv1/ELFv2 and PCREL/non-PCREL kernels, including `.stubs`, `.toc`/`.mygot`, and ftrace trampolines.
- Important symbols/config: `module_elf_check_arch()`, `get_stubs_size()`, `get_got_size()`, `module_frob_arch_sections()`, `create_stub()`, `stub_for_addr()`, `got_for_addr()`, `restore_r2()`, `apply_relocate_add()`. Key configs: `CONFIG_PPC64_ELF_ABI_V2`, `CONFIG_PPC_KERNEL_PCREL`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`.
- Dependencies: PowerPC64 ABI rules (`func_desc_t`, local entry offsets), instruction patching/prefix encoding, ELF64 relocation types, module arch fields (`stubs_section`, `got_section`, `toc_section`, counters for stub/GOT/OOL state).
- Integration role: preprocesses module sections, computes exact stub/GOT capacity from relocation streams, materializes call stubs for external branches, fixes TOC semantics on non-PCREL kernels, and finalizes tracing trampolines.
- Risks: many config forks change semantics materially; REL24/REL34 range handling is subtle; `.TOC.` “dedotify” rewriting mutates symbol/version tables in-place; `restore_r2()` assumes a post-call nop unless livepatch already replaced it.
- Study notes: separate the model into three cases: ELFv1 descriptor-based, ELFv2 local-entry-based, and PCREL+GOT. The core load-time path is section frobbing, then relocation application, then optional ftrace stub setup.

## `sources/bpf-next/arch/powerpc/kernel/msi.c`
- Purpose: thin arch wrapper around platform MSI setup/teardown callbacks for PCI devices.
- Important symbols/config: `arch_setup_msi_irqs()`, `arch_teardown_msi_irqs()`. Notable rule: plain MSI (`PCI_CAP_ID_MSI`) rejects `nvec > 1` on PowerPC.
- Dependencies: `pci_bus_to_host()` for host bridge lookup, `struct pci_controller.controller_ops.setup_msi_irqs` / `teardown_msi_irqs`.
- Integration role: bridges generic PCI MSI enable/disable flows to PHB-specific firmware/platform implementations.
- Risks: returns `-ENOSYS` when callbacks are absent but teardown may still be called later; multi-vector MSI support is explicitly incomplete.
- Study notes: behavior is intentionally minimal; the real platform logic lives behind `controller_ops`.

## `sources/bpf-next/arch/powerpc/kernel/note.S`
- Purpose: emits a PowerPC ELF note advertising kernel capabilities to bootloaders/userland.
- Important symbols/config: `PPCCAP_ULTRAVISOR_BIT`, `PPC_CAPABILITIES_BITMAP`, `ELFNOTE(PowerPC, PPC_ELFNOTE_CAPABILITIES, ...)`. `CONFIG_PPC_POWERNV` decides whether bit 0 is set.
- Dependencies: `<linux/elfnote.h>` and `<asm/elfnote.h>` note-building macros.
- Integration role: bakes capability metadata into the kernel image, especially ultravisor-awareness for PowerNV.
- Risks: bitmap is compile-time only; currently visible surface is tiny, so capability evolution likely needs coordinated consumers.
- Study notes: this is build-time binary metadata, not runtime logic.

## `sources/bpf-next/arch/powerpc/kernel/nvram_64.c`
- Purpose: PPC64 NVRAM partition management plus crash/oops persistence via pstore or `kmsg_dump`, including optional zlib compression.
- Important symbols/config: partition structs `nvram_header` / `nvram_partition`; public helpers `nvram_write_os_partition()`, `nvram_read_partition()`, `nvram_init_os_partition()`, `nvram_create_partition()`, `nvram_remove_partition()`, `nvram_scan_partitions()`. Crash path uses `oops_to_nvram()`, `zip_oops()`, `nvram_pstore_*()`. Key configs: `CONFIG_PPC_PSERIES`, `CONFIG_PPC_POWERNV`, `CONFIG_PSTORE`.
- Dependencies: machine hooks in `ppc_md` (`nvram_read`, `nvram_write`, `nvram_size`), RTAS/NVRAM platform code, `pstore`, `kmsg_dump`, `zlib`, linked list bookkeeping of discovered partitions.
- Integration role: discovers and edits on-device partition headers, allocates OS-specific partitions for RTAS/oops/common/firmware logs, then records panic/oops data early enough to survive catastrophic failures.
- Risks: many paths treat nonpositive backend reads/writes as fatal; partition metadata editing is in-place and checksum-sensitive; crash logging uses static state/spinlock and best-effort compression; index/size handling mixes bytes, blocks, and data-vs-header offsets.
- Study notes: study in two layers: partition table management first, then log persistence formats. The fallback from pstore backend to raw `kmsg_dump` is important for understanding why both paths exist.

## `sources/bpf-next/arch/powerpc/kernel/optprobes.c`
- Purpose: PowerPC kprobe jump optimization backend, generating detour buffers and patching probe sites into direct branches.
- Important symbols/config: `can_optimize()`, `arch_prepare_optimized_kprobe()`, `optimized_callback()`, `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`. Template offsets (`TMPL_*_IDX`) tie this C file to `optprobes_head.S`.
- Dependencies: kprobes core, instruction analysis/emulation (`analyse_instr()`, `emulate_step`), branch construction helpers, text patching, per-arch template symbols from assembly.
- Integration role: decides whether a probed instruction can be safely emulated from a trampoline, allocates a nearby slot, patches in callback/emulation/return branches, then overwrites the original site with a branch to the slot.
- Risks: only kernel text is supported, not module text; branch distance must fit PowerPC relative-branch range both into and out of the detour buffer; template patching assumes exact assembly layout.
- Study notes: read together with `optprobes_head.S`; the C side mostly fills relocation-like holes in the assembly template.

## `sources/bpf-next/arch/powerpc/kernel/optprobes_head.S`
- Purpose: assembly template for optprobe detour buffers plus a statically reserved executable slot area.
- Important symbols/config: `optinsn_slot` reserve, `optprobe_template_entry`, `optprobe_template_op_address`, `optprobe_template_call_handler`, `optprobe_template_insn`, `optprobe_template_call_emulate`, `optprobe_template_ret`, `optprobe_template_end`. `CONFIG_PPC64` changes register save/restore and immediate-load placeholder length.
- Dependencies: stack frame macros, PACA TOC loading on PPC64, ABI-specific save/restore helpers.
- Integration role: provides the exact instruction sequence copied and patched by `optprobes.c` into live trampolines.
- Risks: any layout change affects hardcoded `TMPL_*` offsets in C; slot area must stay within branch reach of optimized probe sites.
- Study notes: the template builds a synthetic `pt_regs`, calls `optimized_callback`, emulates the trapped instruction, restores machine state, then branches back to the computed post-emulation NIP.

## `sources/bpf-next/arch/powerpc/kernel/paca.c`
- Purpose: early allocation and initialization of per-CPU area (`paca`) structures and associated shared hypervisor data on PPC64.
- Important symbols/config: `alloc_paca_data()`, `allocate_paca_ptrs()`, `allocate_paca()`, `initialise_paca()`, `setup_paca()`, `free_unused_pacas()`. Optional companions: `new_lppaca()` under `CONFIG_PPC_PSERIES`, `new_slb_shadow()` under `CONFIG_PPC_64S_HASH_MMU`.
- Dependencies: memblock early allocator, NUMA early node mapping, PACA/LPPACA/SLB data structures, ultravisor page sharing for secure guests, SPRG register setup.
- Integration role: establishes the core per-CPU runtime anchor used by low-level assembly, exception handling, scheduling, and MMU code very early in boot.
- Risks: boot CPU allocation path temporarily flips memblock bottom-up mode; some allocations are later “ugly fixup” freed depending on radix mode; real-mode accessibility constraints shape allocation limits.
- Study notes: distinguish plain PACA allocation from pSeries `lppaca` sharing and hash-MMU `slb_shadow` support. `setup_paca()` is the architectural handoff point into SPRG/r13 state.

## `sources/bpf-next/arch/powerpc/kernel/pci-common.c`
- Purpose: shared PowerPC PCI host-bridge, resource, IRQ, legacy I/O, and bus-scanning support used by both 32-bit and 64-bit variants.
- Important symbols/config: controller lifecycle (`pcibios_alloc_controller()`, `pcibios_free_controller()`), PHB numbering (`get_phb_number()`), IRQ mapping (`pci_read_irq_line()` and notifier-managed `pci_intx_virq` refs), resource survey/allocation (`pcibios_resource_survey()` and helpers), PHB scan entry `pcibios_scan_phb()`.
- Dependencies: `struct pci_controller`, OF/device-tree helpers, `ppc_md` machine hooks, PCI core fixup infrastructure, irqdomain/MSI subsystems, hotplug/resource APIs.
- Integration role: central glue between generic Linux PCI enumeration/resource assignment and PowerPC-specific PHB topology, firmware data, legacy mapping rules, and DMA/IRQ quirks.
- Risks: many global mutable lists/bitmaps (`hose_list`, `phb_bitmap`, INTx tracking) require locking discipline; resource handling intentionally mutates broken firmware assignments; several behaviors depend on PCI flags like `PCI_PROBE_ONLY` / `PCI_REASSIGN_ALL_RSRC`.
- Study notes: the big conceptual areas are PHB discovery/numbering, OF `ranges` translation into resources, IRQ mapping lifetime, and the two-pass resource claim/reassign flow.

## `sources/bpf-next/arch/powerpc/kernel/pci-hotplug.c`
- Purpose: PCI hotplug add/remove support for PowerPC buses rooted in OF/PHB metadata.
- Important symbols/config: `pci_find_bus_by_node()`, `pcibios_release_device()`, `pci_hp_remove_devices()`, `pci_hp_add_devices()`, plus helper `traverse_siblings_and_scan_slot()`.
- Dependencies: `pci_dn` firmware data, bus children lists, PHB controller `probe_mode`, EEH cleanup expectations.
- Integration role: removes device subtrees safely, rescans OF-described hotplugged subtrees, and finishes by re-running resource claiming via `pcibios_finish_adding_to_bus()`.
- Risks: legacy-probe hotplug rescans selectively based on OF child/sibling traversal and bridge class detection; device-node/PCI-device lifetime coordination is delicate because `pci_dn` free is deferred.
- Study notes: contrast `PCI_PROBE_DEVTREE` versus `PCI_PROBE_NORMAL`; hotplug support largely reuses existing scan/resource helpers rather than inventing a separate path.

## `sources/bpf-next/arch/powerpc/kernel/pci_32.c`
- Purpose: 32-bit PowerPC PCI initialization and OF-bus-number mapping support layered on top of common PCI code.
- Important symbols/config: globals `isa_io_base`, `pci_dram_offset`, `pcibios_assign_bus_offset`; `pcibios_init()`; OF mapping helpers under `CONFIG_PPC_PCI_OF_BUS_MAP`; syscall `pciconfig_iobase`.
- Dependencies: common PCI infrastructure in `pci-common.c`, OF nodes/properties, memblock for `/proc` device-tree property creation, machine hooks in `ppc_md`.
- Integration role: scans all registered PHBs, optionally renumbers buses, optionally builds an OF-bus-to-kernel-bus map, then runs shared resource survey and machine-specific fixups.
- Risks: OF bus-map logic exists only on selected configs/platforms and depends on already-created PCI devices; `pciconfig_iobase` is pre-domain-era ABI and returns controller-wide physical offsets.
- Study notes: this file is mostly boot-time orchestration and compatibility glue, not core PCI mechanics.

## `sources/bpf-next/arch/powerpc/kernel/pci_64.c`
- Purpose: 64-bit PowerPC PCI initialization plus PHB I/O space mapping/unmapping and 64-bit-specific `pciconfig_iobase` behavior.
- Important symbols/config: `pcibios_init()`, `pcibios_map_phb_io_space()`, `pcibios_map_io_space()`, `pcibios_unmap_io_space()`, `ioremap_phb()`, syscall `pciconfig_iobase`.
- Dependencies: vmalloc/ioremap infrastructure, common PCI code, OF machine compatibility checks (special MacRISC4 AGP hack), optional NUMA `pcibus_to_node()`.
- Integration role: maps host bridge I/O windows into kernel virtual space before or during scan, enables PCI domains by default, then delegates scan/resource handling to common code.
- Risks: PHB I/O mapping assumes page-aligned physical ranges after explicit alignment adjustment; partial bridge hot-unmap on Book3S64 only flushes hash mappings, not full page-table teardown.
- Study notes: the major difference from 32-bit is explicit virtual mapping of PHB I/O windows and always-on domain support.

## `sources/bpf-next/arch/powerpc/kernel/pci_dn.c`
- Purpose: manages `pci_dn` firmware metadata objects associated with PCI OF nodes, including VF synthetic nodes and EEH attachment.
- Important symbols/config: lookup helpers `pci_get_pdn()` / `pci_get_pdn_by_devfn()`, creation/destruction `pci_add_device_node_info()` / `pci_remove_device_node_info()`, VF helpers `add_sriov_vf_pdns()` / `remove_sriov_vf_pdns()`, subtree init `pci_devs_phb_init_dynamic()`.
- Dependencies: OF node hierarchy, `struct pci_controller`, optional `CONFIG_EEH` and `CONFIG_PCI_IOV`, PCI fixup hook `pci_dev_pdn_setup`.
- Integration role: gives PCI devices fast access to firmware-side topology/class/vendor data and maintains synthetic entries when the PCI core creates devices that lack OF nodes, especially SR-IOV VFs.
- Risks: lifetime is subtle: `pci_dn` removal may be deferred until `pci_dev` release; VF lists are hung off parent bridge metadata and must stay synchronized with PCI core SR-IOV state.
- Study notes: separate fast-path lookup from slow hierarchy walk. The file is primarily about identity/lifetime, not configuration space access.

## `sources/bpf-next/arch/powerpc/kernel/pci_of_scan.c`
- Purpose: device-tree-driven PCI enumeration helpers shared by 32-bit and 64-bit PowerPC.
- Important symbols/config: `pci_parse_of_flags()`, `of_create_pci_dev()`, `of_scan_pci_bridge()`, `of_scan_bus()`, `of_rescan_bus()`. `of_pci_parse_addrs()` populates BAR resources from `assigned-addresses` or `reg`.
- Dependencies: OF properties (`reg`, `assigned-addresses`, `ranges`, `bus-range`), PCI core dev/bus constructors, platform bus/resource translation helpers.
- Integration role: converts OF-described topology and resources into live `pci_dev` / `pci_bus` objects when PHBs use `PCI_PROBE_DEVTREE`.
- Risks: property parsing is strict about cell lengths and silently falls back in some cases; when only `reg` exists, resources are marked `IORESOURCE_UNSET`, pushing later fixup/assignment responsibility elsewhere.
- Study notes: read this as the OF enumeration front-end to the generic PCI core. Bridge scanning recursively combines OF topology discovery with later `pcibios_setup_bus_self()` fixups.

## `sources/bpf-next/arch/powerpc/kernel/pmc.c`
- Purpose: minimal PMC/perf interrupt hardware reservation layer plus a POWER4 PMC enable sequence.
- Important symbols/config: `reserve_pmc_hardware()`, `release_pmc_hardware()`, global callback `perf_irq`, fallback handler `dummy_perf()`, `power4_enable_pmcs()` under `CONFIG_PPC_BOOK3S_64`.
- Dependencies: raw spinlock ownership serialization, CPU/perf monitor feature macros, low-level SPR/PMR accessors.
- Integration role: arbitrates exclusive ownership of performance monitor interrupt handling between subsystems and provides a safe disabled default.
- Risks: ownership tracking is by raw caller return address for debugging only; `dummy_perf()` clears different enable bits depending on CPU/config and must remain aligned with PMU exception semantics.
- Study notes: this file is intentionally small; real PMU programming is elsewhere.

## `sources/bpf-next/arch/powerpc/kernel/ppc_save_regs.S`
- Purpose: snapshots current register state into a `pt_regs`-like buffer for debugging/introspection.
- Important symbols/config: single exported entry `ppc_save_regs`; PPC32 uses `stmw`, PPC64 uses `SAVE_GPRS` and records `SOFTE` from PACA.
- Dependencies: `STACK_INT_FRAME_REGS` offsets/macros, PACA softirq mask on PPC64, LR save-area conventions.
- Integration role: utility assembly routine for callers that need an approximate current register image without entering via a normal exception path.
- Risks: comment explicitly notes it does not capture the caller’s caller accurately because the immediate caller has already executed its prologue.
- Study notes: it synthesizes a partial exception frame in-place rather than triggering an actual trap.

## `sources/bpf-next/arch/powerpc/kernel/proc_powerpc.c`
- Purpose: creates PowerPC `/proc` entries, especially PPC64 `powerpc/systemcfg` and RTAS-related directories/symlinks.
- Important symbols/config: `page_map_proc_ops`, `systemcfg_data_store`, `systemcfg`, `proc_ppc64_init()` under `CONFIG_PPC64_PROC_SYSTEMCFG`, and `proc_ppc64_create()`.
- Dependencies: procfs, `memblock_phys_mem_size()`, cache metadata `ppc64_caches`, firmware feature detection, RTAS device-tree presence.
- Integration role: exposes a page-mapped system configuration block to user space and standardizes `/proc/powerpc` / `/proc/ppc64` namespace setup.
- Risks: `systemcfg` contents are initialized once and mapped directly; RTAS proc layout depends on `/rtas` existence in the device tree.
- Study notes: the file is interface glue for legacy userspace ABI, not scheduling or hardware control logic.

## `sources/bpf-next/arch/powerpc/kernel/process.c`
- Purpose: core PowerPC process/thread machine-state management: FP/Altivec/VSX/SPE save/restore, transactional memory handling, context switching, thread creation, debug/watchpoints, register dumps, and misc prctl-style controls.
- Important symbols/config: facility control helpers (`msr_check_and_set()`, `giveup_*()`, `flush_*_to_thread()`, `restore_math()`), TM paths (`tm_reclaim_*()`, `tm_recheckpoint_*()`, `restore_tm_state()`), context switch `__switch_to()`, fork/exec paths `copy_thread()`, `start_thread()`, diagnostics `show_regs()` / `show_stack()`. Heavy config branching: `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PPC_FPU`, `CONFIG_ALTIVEC`, `CONFIG_VSX`, `CONFIG_SPE`, `CONFIG_PPC64`, debug-register configs.
- Dependencies: low-level MSR/SPR access, scheduler/thread structs, PACA/MMU helpers, trap/stack macros, hardware breakpoint backends, livepatch/kprobes/ftrace interactions.
- Integration role: this is the architecture’s central task-state engine, coordinating lazy/non-lazy math state, TM checkpointed state, debug registers, kernel/user thread startup, and backtrace/register reporting.
- Risks: extremely configuration-sensitive; many correctness conditions rely on preemption/IRQ state, TM mode, and exact MSR bit transitions; context-switch ordering is critical because some code after `_switch()` never runs for freshly created tasks.
- Study notes: break it into domains when reading: facility state management, TM, debug/watchpoints, switch/fork/exec, and diagnostics. The lazy restore model and TM interactions are the highest-complexity areas.
