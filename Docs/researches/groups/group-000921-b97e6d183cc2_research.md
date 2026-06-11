## `sources/bpf-next/arch/x86/kernel/acpi/boot.c`
- Purpose: x86 ACPI boot glue for early table discovery, MADT/FADT/HPET parsing, interrupt model selection, CPU/IOAPIC enumeration, and ACPI-driven hotplug helpers.
- Important symbols/config: global policy flags like `acpi_disabled`, `acpi_noirq`, `acpi_pci_disabled`, `acpi_lapic`, `acpi_ioapic`, `acpi_irq_model`; boot params via `early_param("acpi", ...)`, `early_param("pci", ...)`, `early_param("acpi_sci", ...)`; DMI quirk tables `acpi_dmi_table` and `_late`.
- Dependencies: ACPI core table walkers (`acpi_table_parse*`), x86 APIC/IOAPIC topology code (`topology_register_apic`, `mp_register_ioapic`, `mp_map_gsi_to_irq`), DMI, HPET, PCI ACPI init, Xen/hypervisor detection, e820 reservation.
- Integration role: this is the handoff layer between firmware ACPI tables and x86 runtime topology/IRQ setup; it also exposes exported helpers used elsewhere (`acpi_register_gsi`, `acpi_gsi_to_irq`, `acpi_map_cpu`, `acpi_register_ioapic`, `acpi_get_cpu_uid`).
- Risks: heavy dependence on firmware correctness and ordering; many mutable globals influence later subsystems; IRQ override handling is full of compatibility quirks; IOAPIC registration and hotplug rely on lock discipline around `acpi_ioapic_lock`.
- Study notes: follow the init flow `acpi_boot_table_init()` -> `early_acpi_boot_init()` -> `acpi_boot_init()`; MADT parsing is split into early LAPIC-address setup and later full LAPIC/IOAPIC enumeration; SCI setup and ISA-to-GSI overrides are key to understanding ACPI interrupt routing.

## `sources/bpf-next/arch/x86/kernel/acpi/cppc.c`
- Purpose: x86 CPPC backend, primarily for AMD/Hygon, implementing FFH register access, highest-performance queries, preferred-core detection, and scheduler frequency invariance setup.
- Important symbols/config: `cpc_supported_by_cpu()`, `cpc_read_ffh()`, `cpc_write_ffh()`, `amd_get_highest_perf()`, `amd_detect_prefcore()`, `amd_get_boost_ratio_numerator()`; constants `CPPC_HIGHEST_PERF_PERFORMANCE` and `CPPC_HIGHEST_PERF_PREFCORE`; cached state in `amd_pref_core_detected` and `boost_numerator`.
- Dependencies: ACPI CPPC layer (`cppc_get_perf_caps`, `cppc_get_highest_perf`), AMD MSRs (`MSR_AMD_CPPC_CAP1`), topology (`get_topology_cpu_type()`), scheduler invariance (`freq_invariance_set_perf_ratio()`), CPU feature checks.
- Integration role: bridges generic ACPI CPPC and AMD-specific performance semantics so amd-pstate/scheduler code can get stable boost and preferred-core data.
- Risks: vendor/model gating is table-driven and brittle; several paths use hardcoded performance numerators for specific Zen families; preferred-core detection is cached globally after sampling online CPUs, so behavior assumes homogeneous enough system state.
- Study notes: the key branch is “MSR-native CPPC vs ACPI CPPC fallback”; preferred-core support is inferred by observing differing `highest_perf` values across online CPUs, not by a dedicated explicit flag.

## `sources/bpf-next/arch/x86/kernel/acpi/cstate.c`
- Purpose: x86 ACPI C-state support, especially bus-mastering policy for C3-like states and FFH/`MWAIT`-based idle-state probing and entry.
- Important symbols/config: `acpi_processor_power_init_bm_check()`, `acpi_processor_ffh_cstate_probe()`, `acpi_processor_ffh_cstate_enter()`, `acpi_processor_ffh_play_dead()`; per-CPU `cpu_cstate_entry`; `mwait_supported[]`.
- Dependencies: ACPI processor C-state structures, CPUID leaf `CPUID_LEAF_MWAIT`, vendor/family checks, `call_on_cpu()`, `mwait_idle_with_hints()`, `mwait_play_dead()`.
- Integration role: supplies the architecture-specific implementation that lets ACPI processor idle code convert FFH C-state descriptions into actual `MWAIT` hints and entry paths.
- Risks: correctness depends on firmware-provided FFH encodings matching hardware `MWAIT` support; `bm_check`/`bm_control` logic is vendor- and family-specific; per-CPU state must exist before probing and be indexed consistently by `cx->index`.
- Study notes: split the file mentally into two halves: C3 bus-master/cache policy and FFH/`MWAIT` machinery. `reg->access_size & 0x2` on Intel controls whether `bm_sts_skip` is set.

## `sources/bpf-next/arch/x86/kernel/acpi/madt_playdead.S`
- Purpose: minimal assembly trampoline that hands a CPU to BIOS/firmware using the ACPI MADT multiprocessor wakeup reset vector.
- Important symbols/config: `asm_acpi_mp_play_dead`; inputs are `rdi` = reset vector and `rsi` = identity-map PGD.
- Dependencies: CR4/CR3 manipulation, identity-mapped page tables prepared in C, reset vector supplied by MADT wakeup parsing.
- Integration role: final low-level step used by ACPI MP offlining/play-dead code in `madt_wakeup.c`.
- Risks: assumes the trampoline itself is reachable before and after CR3 switch; disabling `CR4.PGE` and jumping through firmware vector is unforgiving if mappings are wrong.
- Study notes: the sequence is intentionally tiny: clear global pages, load identity CR3, jump to reset vector.

## `sources/bpf-next/arch/x86/kernel/acpi/madt_wakeup.c`
- Purpose: implements ACPI MADT multiprocessor wakeup support for secondary CPU bringup and BIOS-assisted CPU offlining.
- Important symbols/config: mailbox state `acpi_mp_wake_mailbox_paddr` / `acpi_mp_wake_mailbox`; reset setup `acpi_mp_setup_reset()`; callbacks `acpi_wakeup_cpu()`, `acpi_mp_play_dead()`, `acpi_mp_cpu_die()`; parser `acpi_parse_mp_wake()`.
- Dependencies: ACPI MADT MP wakeup subtable format, memblock page-table allocation, x86 identity mapping helpers, SMP/APIC callbacks, hotplug offlining controls.
- Integration role: wires firmware-provided MP wake mailbox/reset-vector data into `smp_ops` and `apic_update_callback()`, enabling ACPI-based secondary wakeup instead of legacy startup paths.
- Risks: shared firmware mailbox requires strict ordering via `smp_store_release()`/`READ_ONCE()`; versioned MADT entry sizes are manually validated; offlining is disabled when reset-vector support is absent or setup fails.
- Study notes: `acpi_parse_mp_wake()` is the main entry; version 1 adds reset-vector support needed for CPU offlining, while mailbox-only support is enough for wakeup.

## `sources/bpf-next/arch/x86/kernel/acpi/sleep.c`
- Purpose: x86-specific ACPI suspend-to-RAM plumbing, especially preparation of the low-memory wakeup path and CPU state snapshot before entering S3.
- Important symbols/config: `acpi_get_wakeup_address()`, `x86_acpi_enter_sleep_state()`, `x86_acpi_suspend_lowlevel()`, `acpi_realmode_flags`, `acpi_sleep_setup()` boot parser.
- Dependencies: real-mode wakeup header/layout, GDT/MSR/CR register save helpers, tracing pause/unpause, SMP startup state on 64-bit, hypervisor-sensitive S4 signature policy.
- Integration role: provides the `acpi_suspend_lowlevel` function pointer used by ACPI core to enter the architecture-specific suspend/resume path.
- Risks: tightly coupled to real-mode wakeup structures and assembly restore paths; 32-bit and 64-bit behavior diverges significantly; writes into `current->thread.sp` on 64-bit SMP are intentional but subtle.
- Study notes: read together with `sleep.h` and `wakeup_{32,64}.S`; the C code prepares headers and magic values, then `do_suspend_lowlevel()` handles actual suspend/resume control flow.

## `sources/bpf-next/arch/x86/kernel/acpi/sleep.h`
- Purpose: shared declarations for the x86 ACPI suspend/wakeup implementation spanning C and assembly.
- Important symbols/config: exported globals `saved_video_mode`, `saved_magic`, `wake_sleep_flags`; entry points `wakeup_long64()`, `do_suspend_lowlevel()`, `x86_acpi_suspend_lowlevel()`, `x86_acpi_enter_sleep_state()`.
- Dependencies: low-level wakeup assembly and ACPI sleep code.
- Integration role: ABI boundary between `sleep.c` and the architecture-specific assembly wakeup paths.
- Risks: this header is effectively part of a hand-maintained C/asm ABI, so symbol names and calling conventions must stay in sync.
- Study notes: small file, but every declaration matters because most are consumed across language boundaries.

## `sources/bpf-next/arch/x86/kernel/acpi/wakeup_32.S`
- Purpose: 32-bit suspend/resume assembly path for saving minimal processor context, entering ACPI S3, and restoring execution after wake.
- Important symbols/config: `wakeup_pmode_return`, `do_suspend_lowlevel`, saved state symbols like `saved_magic`, `saved_eip`, `saved_idt`, `saved_ldt`, `saved_context_*`.
- Dependencies: segment selectors, saved processor state helpers, `x86_acpi_enter_sleep_state`, processor restore routines.
- Integration role: resumes protected-mode execution after firmware wakeup and underpins `x86_acpi_suspend_lowlevel()` on 32-bit.
- Risks: uses a magic-value guard and infinite loop on mismatch; relies on exact saved register/global layout; no safety net if saved state is corrupted.
- Study notes: two main phases: `save_registers`/sleep entry and `wakeup_pmode_return`/resume. The `.data` symbols are part of the runtime protocol with C code and other assembly.

## `sources/bpf-next/arch/x86/kernel/acpi/wakeup_64.S`
- Purpose: 64-bit suspend/resume assembly path that snapshots registers/CR state, calls into ACPI S3, and restores the machine on wake or failure.
- Important symbols/config: `wakeup_long64`, `do_suspend_lowlevel`, saved scalars `saved_rip`, `saved_rsp`, `saved_rbp`, `saved_rbx`, `saved_magic`.
- Dependencies: pt-regs layout offsets, processor save/restore helpers, `x86_acpi_enter_sleep_state`, optional KASAN stack unpoisoning.
- Integration role: the 64-bit counterpart to `wakeup_32.S`, paired with `sleep.c` to resume the original kernel context from low-memory wakeup code.
- Risks: restoring CR0/CR2/CR3/CR4 and flags must happen in the correct order; magic mismatch traps forever; stack handling is delicate because execution starts in low memory then jumps back to restored kernel context.
- Study notes: unlike 32-bit, this path stores a fuller pseudo-`pt_regs` snapshot in `saved_context`; the resume label also doubles as the failure path if S3 entry returns immediately.

## `sources/bpf-next/arch/x86/kernel/alternative.c`
- Purpose: central x86 text-patching engine for alternatives, retpolines, return-thunk rewriting, IBT/CFI/FineIBT transformations, SMP lock-prefix patching, and generic runtime text poking.
- Important symbols/config: `apply_alternatives()`, `apply_retpolines()`, `apply_returns()`, `apply_seal_endbr()`, `alternative_instructions()`, `text_poke*()`, `smp_text_poke_*()`; debug knobs `debug-alternative`, `noreplace-smp`, `cfi=...`; global `alternatives_patched`, `cfi_mode`.
- Dependencies: instruction decoder (`insn_decode_kernel`), text patching/TLB sync helpers, CET IBT, objtool-generated site tables (`__alt_instructions`, `__retpoline_sites`, `__cfi_sites`, etc.), module execmem, perf text-poke events, temporary MM mappings.
- Integration role: this file is the post-boot code-rewriting hub that specializes generic kernel text to the actual CPU and enabled mitigations, and it exposes the reusable runtime text patching primitives used by other subsystems.
- Risks: extremely high coupling to exact instruction encodings and linker-generated metadata; many paths are config-sensitive (`CONFIG_FINEIBT`, `CONFIG_MITIGATION_ITS`, `CONFIG_SMP`, `CONFIG_X86_KERNEL_IBT`); mistakes can silently corrupt executable text or control-flow integrity.
- Study notes: read in layers: basic alternative patching, retpoline/return thunk rewrites, FineIBT/CFI rewriting, then generic text poke infrastructure. `smp_text_poke_batch_finish()` is the core SMP-safe multi-byte patch algorithm using INT3 emulation.

## `sources/bpf-next/arch/x86/kernel/amd_gart_64.c`
- Purpose: AMD64 GART-based DMA/IOMMU implementation used to remap DMA for devices that cannot directly address all system RAM.
- Important symbols/config: aperture bookkeeping `iommu_bus_base`, `iommu_size`, `iommu_pages`, `iommu_gatt_base`; allocation state `iommu_gart_bitmap`, `next_bit`, `need_flush`; DMA ops `gart_dma_ops`; options parser `gart_parse_options()`.
- Dependencies: AMD northbridge/GART helpers (`amd_nb_has_feature`, `amd_flush_garts`, `enable_gart_translation`), AGP backend/GATT table, DMA direct API, scatterlist helpers, syscore resume hooks.
- Integration role: supplies `dma_ops` for the platform when the AMD GART aperture is used as an IOMMU, including map/unmap for single buffers, SG lists, and coherent allocations.
- Risks: limited to `< 1TB` physical addresses; aperture exhaustion is handled poorly by necessity; lazy flush policy is globally serialized and hardware-sensitive; interaction with AGP/no-AGP modes and suspend resume is subtle.
- Study notes: follow the path `gart_iommu_init()` -> aperture discovery/setup -> bitmap allocator -> DMA ops. The SG code merges contiguous segments opportunistically and falls back to simpler mapping on overflow.

## `sources/bpf-next/arch/x86/kernel/amd_nb.c`
- Purpose: shared discovery/cache layer for AMD/Hygon northbridge metadata, GART flush control, and a few family-specific L3/erratum helpers.
- Important symbols/config: `amd_nb_num()`, `amd_nb_has_feature()`, `node_to_amd_nb()`, `amd_get_mmconfig_range()`, `amd_get_subcaches()`, `amd_set_subcaches()`, `amd_flush_garts()`.
- Dependencies: AMD node PCI helpers (`amd_node_get_func()`), CPUID/family checks, PCI config space, per-node misc/link devices.
- Integration role: foundational service layer used by GART/IOMMU and other AMD-specific code to find per-node PCI functions and feature flags.
- Risks: initialization assumes every node has a function-3 misc device; feature enablement is family/model-gated; GART flushing uses cached config values and serialized polling, so broken enumeration disables downstream functionality.
- Study notes: `amd_cache_northbridges()` builds the per-node table; `amd_cache_gart()` then enables the `AMD_NB_GART` feature only if flush bookkeeping succeeds.

## `sources/bpf-next/arch/x86/kernel/amd_node.c`
- Purpose: AMD Zen-era node and SMN/HSMP access support, including exclusive PCI-config reservation and optional debugfs accessors.
- Important symbols/config: `amd_node_get_func()`, `amd_smn_read()`, `amd_smn_write()`, `amd_smn_hsmp_rdwr()`; internal `amd_roots`, `smn_mutex`, `smn_exclusive`; boot option `amd_smn_debugfs_enable`.
- Dependencies: PCI root-host enumeration, exclusive config-space reservation (`pci_request_config_region_exclusive`), debugfs, `amd_num_nodes()`, Zen CPU feature detection.
- Integration role: maps logical AMD nodes to root devices and exposes the common SMN transport used by AMD platform code.
- Risks: SMN accesses have weak error detectability by design; code assumes roots can be evenly partitioned across nodes; enabling debugfs allows raw register access and taints the kernel on writes.
- Study notes: initialization is gated on `X86_FEATURE_ZEN`; the core abstraction is `__amd_smn_rw()`, which multiplexes between normal SMN and HSMP index/data register pairs.

## `sources/bpf-next/arch/x86/kernel/aperture_64.c`
- Purpose: early-boot aperture repair/allocation logic for AMD GART/IOMMU systems when BIOS or AGP bridge programming is missing or inconsistent.
- Important symbols/config: `gart_iommu_hole_init()`, `early_gart_iommu_check()`, `allocate_aperture()`, `search_agp_bridge()`; policy globals like `fallback_aper_order`, `fallback_aper_force`, `fix_aperture`, `gart_fix_e820`.
- Dependencies: raw early PCI config access, memblock allocation, e820 reservation/update, crash dump / vmcore exclusion hooks, AMD northbridge identification.
- Integration role: runs before full PCI init to ensure a valid GART aperture exists and is consistently programmed across nodes, then arranges for later GART IOMMU initialization.
- Risks: can reserve and permanently sacrifice RAM to fabricate an aperture; direct early PCI programming is fragile; kdump/kexec interactions are explicitly handled because stale apertures can overlap RAM and corrupt memory.
- Study notes: there are two separate concerns: sanity-check/reserve preexisting apertures (`early_gart_iommu_check`) and fully allocate/program/fix them (`gart_iommu_hole_init`).

## `sources/bpf-next/arch/x86/kernel/apic/Makefile`
- Purpose: build manifest for x86 APIC/IO-APIC objects, with ordering constraints that affect runtime probe selection.
- Important symbols/config: `KCOV_INSTRUMENT := n`; object selection by `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_IO_APIC`, `CONFIG_PCI_MSI`, `CONFIG_SMP`, `CONFIG_X86_64`, `CONFIG_X86_X2APIC`, `CONFIG_X86_NUMACHIP`, `CONFIG_X86_UV`, `CONFIG_AMD_SECURE_AVIC`.
- Dependencies: Kbuild config symbols; probe ordering is encoded by object list order.
- Integration role: determines which APIC implementations get built and, on x86_64, which probe backends are tried first; also ensures `probe_$(BITS).o` ordering for 32-bit/64-bit behavior.
- Risks: comments explicitly note listing order matters for APIC probing, so reordering object lines can change runtime behavior without source-level logic changes.
- Study notes: this is a good reminder that some x86 APIC selection logic is build-order-sensitive, not just feature-flag-sensitive.
