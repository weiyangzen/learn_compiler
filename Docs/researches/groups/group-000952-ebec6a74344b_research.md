## `sources/bpf-next/arch/x86/pci/fixup.c`
- Purpose: x86 PCI quirk table for device-, bridge-, DMI-, and suspend/resume-specific hardware workarounds; almost every function is registered through `DECLARE_PCI_FIXUP_*` for a particular probe phase.
- Important symbols: many small one-off fixups plus a few larger mechanisms: `pcie_rootport_aspm_quirk()` with `quirk_pcie_aspm_ops`/`quirk_aspm_offset[]`, `pci_amd_enable_64bit_bar()`, `rs690_fix_64bit_dma()`, ChromeOS L1SS save/restore state, AMD PME suspend/resume masking, and DMI tables for machine-specific behavior.
- Dependencies/config: uses PCI core config helpers, DMI matching, suspend hooks, HPET globals, AMD SMN access, `CONFIG_HPET_TIMER`, `CONFIG_PHYS_ADDR_T_64BIT`, `CONFIG_AMD_NODE`, and `CONFIG_SUSPEND`.
- Integration role: runs after generic enumeration to correct BAR semantics, IRQs, PME support, bridge transparency, MMIO windows, ROM shadowing, ASPM writes, DMA reachability, and power-state policy before normal drivers rely on device state.
- Risks/study notes: many fixes directly write undocumented config bytes or global bridge state; ordering matters because the macros bind to `EARLY`, `HEADER`, `FINAL`, `RESUME`, `SUSPEND`, etc. The file is a catalog of “policy by exception,” so when debugging odd PCI behavior on x86, check whether a quirk silently changed the device first.

## `sources/bpf-next/arch/x86/pci/i386.c`
- Purpose: i386 PCI resource survey/allocation layer that preserves workable firmware BAR assignments when possible and reassigns only broken or conflicting resources.
- Important symbols: firmware BAR cache `struct pcibios_fwaddrmap`, `pcibios_align_resource()`, tree walks `pcibios_allocate_bus_resources()` / `pcibios_allocate_resources()`, ROM handling, and `pcibios_assign_resources()` as an `fs_initcall`.
- Dependencies/config: relies on global PCI root-bus lists, bridge claiming, `pci_assign_unassigned_resources()`, E820 late reservations, IO-APIC resource insertion, and optional SR-IOV resource ranges under `CONFIG_PCI_IOV`.
- Integration role: sits between raw enumeration and final driver use, surveying bridge windows first, then enabled devices, then disabled devices, while keeping enough firmware address history for possible later reinstatement.
- Risks/study notes: the fw-address cache has a lockless allocation window between lookup and insertion; the code tolerates duplicates because it stores per-device mappings, but it is subtle. Also note the ISA alignment rules: I/O regions are intentionally snapped to avoid legacy mirror conflicts.

## `sources/bpf-next/arch/x86/pci/init.c`
- Purpose: ordered arch PCI bootstrap for x86, replacing random `arch_initcall` ordering with an explicit sequence.
- Important symbols: `pci_arch_init()` calls `pci_direct_probe()`, optional `pci_mmcfg_early_init()`, platform hook `x86_init.pci.arch_init()`, MSI domain setup, `pci_pcbios_init()`, `pci_direct_init()`, and DMI probe/alignment checks.
- Dependencies/config: depends on `x86_init` hook tables, direct-config backends, legacy BIOS probing, MMCONFIG, and MSI domain creation.
- Integration role: central dispatcher that chooses/initializes config-space access methods and platform overrides before later subsystem PCI init.
- Risks/study notes: comments explicitly document ordering constraints, especially that BIOS probing may need to run before direct init to seed `pcibios_last_bus`; if PCI discovery differs across platforms, this function is the top-level flow to inspect.

## `sources/bpf-next/arch/x86/pci/intel_mid.c`
- Purpose: special PCI backend for Intel MID/Moorestown/Lincroft/Langwell systems with mixed MMCONFIG/type-1 behavior, fixed BAR devices, and nonstandard IRQ/power handling.
- Important symbols: `fixed_bar_cap()`, `pci_device_update_fixed()`, `type1_access_ok()`, custom `pci_read`/`pci_write`, `intel_mid_pci_irq_enable()` / `_disable()`, `intel_mid_pci_init()`, and fixups for `d3hot_delay`, power-off sequencing, and immovable BARs.
- Dependencies/config: uses `raw_pci_ext_ops`, direct conf1, IO-APIC/GSI mapping, CPU model matching, ACPI noirq, Intel MID power API (`intel_mid_pwr_get_lss_id()`), and PCI fixup registration.
- Integration role: replaces generic root PCI ops on MID, ensures safe config access on buggy silicon, maps PCI INTx to IOAPIC IRQs, and teaches the PCI core that many SoC devices have fixed physical BARs and unusual power semantics.
- Risks/study notes: existence probing is safety-critical because bad type-1 accesses can hang early silicon. The file mixes transport-layer quirks and policy quirks, so reading it from top to bottom is the easiest way to understand MID PCI behavior.

## `sources/bpf-next/arch/x86/pci/irq.c`
- Purpose: legacy x86 PCI INTx routing stack using `$PIR`/`$IRT` tables, chipset-specific routers, ELCR programming, and fallback assignment heuristics.
- Important symbols: routing table parsers `pirq_find_routing_table()` / `pirq_convert_irt_table()`, `struct irq_router` and many chipset `get`/`set` handlers, `pcibios_lookup_irq()`, `pcibios_fixup_irqs()`, and runtime hooks `pcibios_enable_irq` / `pcibios_disable_irq`.
- Dependencies/config: uses DMI quirks, raw PCI access, ACPI/noirq interaction, IO-APIC vs PIC routing, BIOS IRQ routing under `CONFIG_PCI_BIOS`, and many chipset-specific config-space or port-IO registers.
- Integration role: bridges firmware routing descriptions to actual Linux IRQ numbers, sharing one IRQ across all devices on the same PIRQ and programming router hardware where permitted.
- Risks/study notes: this is heavily legacy and heuristic-driven. The same device may be routed via direct PIRQ tables, bridge swizzling, BIOS callbacks, or IO-APIC MP-table lookup. When studying an IRQ anomaly, follow `pcibios_lookup_irq()` and note DMI overrides and `PCI_USE_PIRQ_MASK` behavior.

## `sources/bpf-next/arch/x86/pci/legacy.c`
- Purpose: classic PCI bus discovery path using raw config accesses and BIOS-reported last bus number to find peer host bridges.
- Important symbols: `pci_legacy_init()`, `pcibios_scan_specific_bus()`, `pcibios_fixup_peer_bridges()`, and `pci_subsys_init()` as `subsys_initcall`.
- Dependencies/config: uses `raw_pci_ops`, `pcibios_scan_root()`, `pcibios_last_bus`, `x86_init.pci.init()` / `.init_irq()`, and `jailhouse_paravirt()` to alter probe stride.
- Integration role: fallback enumerator when platform init does not fully own PCI probing; also performs post-scan peer-bus discovery before IRQ init and final `pcibios_init()`.
- Risks/study notes: bus discovery is intentionally conservative and can miss devices if raw config space is unavailable. The Jailhouse stride change is important because it alters function probing density.

## `sources/bpf-next/arch/x86/pci/mmconfig-shared.c`
- Purpose: common ECAM/MMCONFIG region management for x86: discover ECAM windows from known host bridges or ACPI MCFG, validate reservation, maintain the region list, and insert/remove resources.
- Important symbols: `struct pci_mmcfg_region` list operations, hostbridge probes (`pci_mmcfg_e7520`, `pci_mmcfg_intel_945`, `pci_mmcfg_amd_fam10h`, `pci_mmcfg_nvidia_mcp55`), `pci_parse_mcfg()`, `pci_mmcfg_reserved()`, `pci_mmconfig_insert()` / `_delete()`, and early/late init paths.
- Dependencies/config: ACPI, EFI, E820, mutex/RCU, architecture-specific map/unmap hooks, APEI filter hook, and `pci_probe` flag bits.
- Integration role: canonical source of ECAM topology for both 32-bit and 64-bit backends; it decides whether MMCONFIG is trustworthy and exposes hotplug-time insertion/deletion for host bridges.
- Risks/study notes: reservation validation is nuanced and changes between early and late boot; pre-2016 firmware gets stricter E820 checks, later systems rely more on ACPI/EFI evidence. This file is where “MCFG exists” becomes “Linux will actually use ECAM.”

## `sources/bpf-next/arch/x86/pci/mmconfig_32.c`
- Purpose: 32-bit x86 MMCONFIG backend using a single fixmap window retargeted per device access.
- Important symbols: `pci_exp_set_dev_base()`, cached `mmcfg_last_accessed_device`/`_cpu`, `pci_mmcfg_read()` / `_write()`, and exported `pci_mmcfg` raw ops.
- Dependencies/config: uses `FIX_PCIE_MCFG`, `pci_config_lock`, `pci_mmconfig_lookup()`, and MMIO config helpers.
- Integration role: provides `raw_pci_ext_ops` for 32-bit ECAM access once shared MMCONFIG discovery has succeeded.
- Risks/study notes: correctness depends on `pci_config_lock` because the fixmap slot is global and retargeted per access. This backend optimizes repeated accesses on the same CPU/device but is inherently serialized.

## `sources/bpf-next/arch/x86/pci/mmconfig_64.c`
- Purpose: 64-bit ECAM backend that permanently maps full ECAM regions so config space can be accessed locklessly through per-region virtual bases.
- Important symbols: `pci_dev_base()`, `mcfg_ioremap()`, `pci_mmcfg_read()` / `_write()`, `pci_mmcfg_arch_map()` / `_unmap()`, and `pci_mmcfg_arch_init()`.
- Dependencies/config: relies on shared `pci_mmcfg_list`, `ioremap`, RCU lookup, and MMIO config helpers.
- Integration role: architecture-specific half of MMCONFIG on x86_64; after mapping every discovered region it installs `raw_pci_ext_ops = &pci_mmcfg`.
- Risks/study notes: failure to map any region aborts the whole 64-bit MMCONFIG setup. Compared with 32-bit, the design trades memory for simplicity and concurrency.

## `sources/bpf-next/arch/x86/pci/numachip.c`
- Purpose: NumaConnect-specific MMCONFIG accessor variant that protects AMD northbridge bus-0 decoding during remote I/O.
- Important symbols: `limit`, `pci_mmcfg_read_numachip()` / `_write_numachip()`, `pci_mmcfg_numachip`, and `pci_numachip_init()`.
- Dependencies/config: reuses MMCONFIG region lookup and virtual bases, plus raw PCI access to read HyperTransport fabric sizing from AMD NB config register `0x60`.
- Integration role: swaps both `raw_pci_ops` and `raw_pci_ext_ops` to a guarded MMCONFIG backend after computing the highest valid AMD northbridge devfn.
- Risks/study notes: accesses at `bus == 0` and `devfn >= limit` are deliberately suppressed, returning all-ones on reads. That changes enumeration semantics and is easy to miss if debugging absent devices on Numascale hardware.

## `sources/bpf-next/arch/x86/pci/olpc.c`
- Purpose: software-emulated PCI config space for OLPC XO-1/Geode systems that intentionally avoid AMD VSA SMM-based PCI virtualization for several on-chip devices.
- Important symbols: static fake config-header tables (`lxnb_hdr`, `gxfb_hdr`, `isa_hdr`, etc.), `is_simulated()`, `hdr_addr()`, `pci_olpc_read()` / `_write()`, and `pci_olpc_init()`.
- Dependencies/config: falls back to direct conf1 for non-simulated devices, depends on Geode detection `is_geode_lx()`, and uses a small state machine (`bar_probing`) to emulate BAR sizing.
- Integration role: installs a raw PCI backend that makes selected northbridge/southbridge functions appear PCI-like enough for the generic PCI core and drivers.
- Risks/study notes: BAR probing emulation assumes the next access after writing `~0` is a read of the same BAR; that is fine for normal sizing logic but brittle by design. Writes are mostly discarded, so this backend is closer to a controlled illusion than real config space.

## `sources/bpf-next/arch/x86/pci/pcbios.c`
- Purpose: BIOS32 and PCI BIOS discovery plus config-space and IRQ-routing access through BIOS far calls.
- Important symbols: BIOS32/PCI signatures, `bios32_service()`, `check_pcibios()`, `pci_bios_read()` / `_write()`, `pci_find_bios()`, `pcibios_get_irq_routing_table()`, `pcibios_set_irq_routing()`, and `pci_pcbios_init()`.
- Dependencies/config: low-level inline assembly `lcall`, executable mapping of BIOS memory via `set_bios_x()`, global `pci_config_lock`, and boot-time `pci_probe` flags.
- Integration role: last-resort PCI access path for legacy systems, also a source of `pcibios_last_bus` and BIOS-provided IRQ routing tables when direct or ECAM access is unavailable or incomplete.
- Risks/study notes: enabling PCI BIOS intentionally makes the BIOS range executable and writable from the kernel’s perspective. Also, BIOS config access is limited to 256-byte config space; extended config needs other backends.

## `sources/bpf-next/arch/x86/pci/xen.c`
- Purpose: Xen-specific PCI IRQ/MSI integration for PV, HVM, and initial-domain modes, including ACPI GSI registration hooks and MSI domain creation.
- Important symbols: `xen_pcifront_enable_irq()`, `xen_register_pirq()`, HVM/PV/initial-domain MSI setup paths, `xen_create_pci_msi_domain()`, `xen_setup_pci_msi()`, `pci_xen_init()`, `pci_xen_hvm_init()`, and `pci_xen_initial_domain()`.
- Dependencies/config: Xen hypercalls (`PHYSDEVOP_*`), Xen IRQ binding helpers, ACPI GSI registration overrides, MSI core, x86 init hooks, and mode checks (`xen_pv_domain`, `xen_hvm_domain`, `xen_initial_domain`).
- Integration role: replaces native PCI interrupt plumbing with Xen event-channel/pirq machinery, and under HVM can override the MSI domain init hook after APIC setup.
- Risks/study notes: behavior diverges sharply by Xen mode; the file effectively contains three PCI interrupt implementations. MSI setup also has compatibility fallback around segment-aware hypercalls and multi-MSI support.

## `sources/bpf-next/arch/x86/platform/Makefile`
- Purpose: top-level build manifest for x86 platform-specific subdirectories.
- Important symbols/config: unconditional `obj-y` inclusion of `atom/`, `ce4100/`, `efi/`, `geode/`, `intel/`, `intel-mid/`, `olpc/`, etc.
- Dependencies: Kbuild only; each child directory decides its own `CONFIG_*` gating.
- Integration role: determines which platform support trees are traversed during arch build.
- Risks/study notes: unconditional directory inclusion does not mean unconditional object inclusion; inspect each subdirectory Makefile for real feature gates.

## `sources/bpf-next/arch/x86/platform/atom/Makefile`
- Purpose: Kbuild gate for the Atom punit debug module.
- Important symbols/config: `obj-$(CONFIG_PUNIT_ATOM_DEBUG) += punit_atom_debug.o`.
- Dependencies: requires `CONFIG_PUNIT_ATOM_DEBUG`.
- Integration role: isolates a debug-only driver from the rest of Atom platform code.
- Risks/study notes: no built-in default; useful as the entry point for finding where the punit driver becomes selectable.

## `sources/bpf-next/arch/x86/platform/atom/punit_atom_debug.c`
- Purpose: debugfs and optional s2idle diagnostic driver exposing Intel Atom Punit-managed North Complex power states.
- Important symbols: `struct punit_device`, SoC-specific device tables (`punit_device_byt`, `..._tng`, `..._cht`), `punit_dev_state_show()`, `punit_s2idle_check()`, and CPU-ID table `intel_punit_cpu_ids`.
- Dependencies/config: debugfs, seq_file, IOSF MBI register reads, CPU model matching, and optional ACPI+suspend hooks for `acpi_register_lps0_dev()`.
- Integration role: purely diagnostic; publishes `debugfs/punit_atom/dev_power_state` and reports devices still stuck in D0 before s2idle.
- Risks/study notes: state decoding is table-driven from raw Punit registers and assumes only the listed CPU families/layouts. The `MIO` device is intentionally ignored in the suspend precheck because it stays on until very late.

## `sources/bpf-next/arch/x86/platform/ce4100/Makefile`
- Purpose: Kbuild gate for Intel CE4100 platform setup code.
- Important symbols/config: `obj-$(CONFIG_X86_INTEL_CE) += ce4100.o`.
- Dependencies: requires `CONFIG_X86_INTEL_CE`.
- Integration role: selects CE4100-specific boot/platform override code.
- Risks/study notes: minimal wrapper; real behavior is in `ce4100.c`.

## `sources/bpf-next/arch/x86/platform/ce4100/ce4100.c`
- Purpose: CE4100 early platform setup, with custom power-off, reboot policy, ROM/SMP parsing overrides, and PCI init hook wiring.
- Important symbols: `ce4100_power_off()`, `sdv_arch_setup()`, `sdv_pci_init()`, and `x86_ce4100_early_setup()`.
- Dependencies/config: x86 init hook table, serial fixup helpers, OF-based PCI init, `pm_power_off`, and `reboot_type`.
- Integration role: installs CE4100-specific behavior very early so generic x86 init uses the right OEM/platform methods.
- Risks/study notes: power-off is a raw `outb(0x4, 0xcf9)` to an internal 8051 command register; reboot is forced to `BOOT_KBD` because ACPI reset misbehaves with the bootloader.

## `sources/bpf-next/arch/x86/platform/efi/Makefile`
- Purpose: build manifest for x86 EFI platform support.
- Important symbols/config: common objects plus `efi_$(BITS).o`, `efi_stub_$(BITS).o`, optional mixed-mode thunk object, and optional `runtime-map.o`; disables KASAN and GCOV here.
- Dependencies: `CONFIG_EFI`, `CONFIG_EFI_MIXED`, `CONFIG_EFI_RUNTIME_MAP`.
- Integration role: assembles the per-arch EFI runtime, stub, memmap, and quirk code needed by x86.
- Risks/study notes: `KASAN_SANITIZE := n` is significant because EFI low-level code runs in fragile contexts and is intentionally kept out of sanitizer instrumentation.

## `sources/bpf-next/arch/x86/platform/efi/efi.c`
- Purpose: common x86 EFI core: system/config table parsing, EFI memmap import/cleanup, E820 interaction, runtime-region selection, and transition into virtual runtime mode.
- Important symbols: `efi_init()`, `efi_memblock_x86_reserve_range()`, `efi_clean_memmap()`, `efi_remove_e820_mmio()`, `efi_systab_init()`, `efi_config_init()`, `should_map_region()`, `efi_map_regions()`, `__efi_enter_virtual_mode()`, and sysfs attribute exposure for key EFI table addresses.
- Dependencies/config: EFI core, memblock, E820, runtime-support checks, `efi_map_region()`/page-table hooks from arch-specific files, optional UV/RCI2/MOK/COCO/UNACCEPTED table GUID handling.
- Integration role: converts firmware-provided EFI state into Linux-internal tables and decides whether/how runtime services stay usable after boot.
- Risks/study notes: the file deliberately removes large `EfiMemoryMappedIO` ranges from E820 to keep PCI space allocatable, which is subtle but PCI-relevant. Runtime mapping policy differs between 32-bit, 64-bit, mixed mode, and kexec handoff.

## `sources/bpf-next/arch/x86/platform/efi/efi_32.c`
- Purpose: 32-bit x86 implementation of EFI region mapping and `SetVirtualAddressMap()` support.
- Important symbols: `efi_map_region()`, `efi_set_virtual_address_map()`, no-op page-table helpers, and `efi_runtime_update_mappings()` which marks runtime code executable when NX is available.
- Dependencies/config: `ioremap_cache`, page attribute helpers, low-level CR3/GDT switching, assembly stub `efi_call_svam`, and EFI runtime descriptors.
- Integration role: supplies the architecture-specific half of common EFI virtual-mode entry for i386 kernels.
- Risks/study notes: most page-table helpers are stubs because 32-bit uses simpler existing mappings; the critical path is the temporary switch to `initial_page_table` plus flat physical-mode EFI invocation.

## `sources/bpf-next/arch/x86/platform/efi/efi_64.c`
- Purpose: x86_64 EFI runtime implementation: dedicated EFI page tables, VA-space allocator for runtime regions, mixed-mode thunk plumbing, permission tightening, and runtime call context switching.
- Important symbols: `efi_alloc_page_tables()`, `efi_sync_low_kernel_mappings()`, `efi_setup_page_tables()`, `efi_map_region()`, `efi_update_mem_attr()`, `arch_efi_call_virt_setup()` / `_teardown()`, mixed-mode `efi_thunk_*` variable helpers, and `efi_set_virtual_address_map()`.
- Dependencies/config: x86_64 page-table APIs, temporary mm switching, SEV/CC handling, LASS toggling, EFI mixed mode, runtime memattr table support, and assembly thunk helpers.
- Integration role: makes EFI runtime viable and relatively safe on 64-bit, including 32-bit firmware on 64-bit kernels and runtime variable service wrappers.
- Risks/study notes: this file is dense because it combines address-space construction, security policy, and firmware ABI adaptation. Mixed-mode support is especially delicate: arguments must be physically reachable and runtime locking is explicit.

## `sources/bpf-next/arch/x86/platform/efi/efi_stub_32.S`
- Purpose: IA32 assembly stub for calling EFI `SetVirtualAddressMap()` in physical mode with paging temporarily disabled.
- Important symbols: `efi_call_svam`.
- Dependencies/config: uses `__PAGE_OFFSET`, `EFI_svam` offset, CR0 paging bit manipulation, and updates the `efi.runtime` pointer after the call.
- Integration role: low-level bridge used by `efi_32.c` during virtual-mode transition.
- Risks/study notes: this is extremely stateful code: it jumps to the flat alias of itself, rebases the stack by subtracting `PAGE_OFFSET`, disables paging, calls firmware, then restores paging and returns.

## `sources/bpf-next/arch/x86/platform/efi/efi_stub_64.S`
- Purpose: x86_64 ABI adapter from Linux calling convention to native 64-bit EFI calling convention.
- Important symbols: `__efi_call`.
- Dependencies/config: uses `CALL_NOSPEC`, stack realignment, and register reshuffling.
- Integration role: common low-level helper for 64-bit EFI runtime invocations.
- Risks/study notes: short but critical; it is annotated `ANNOTATE_NOCFI_SYM` because EFI code has no CFI metadata, so control-flow tooling must be told not to object.

## `sources/bpf-next/arch/x86/platform/efi/efi_thunk_64.S`
- Purpose: thunk from a 64-bit kernel into 32-bit EFI runtime services after `ExitBootServices()`.
- Important symbols: `__efi64_thunk`, return trampoline `__efi64_thunk_ret_tramp`, and global `efi_mixed_mode_stack_pa`.
- Dependencies/config: depends on a 1:1 mapped low stack, physical kernel-text alias calculations, and far returns between `__KERNEL32_CS` and `__KERNEL_CS`.
- Integration role: assembly half of mixed-mode runtime support used by `efi_64.c` thunk wrappers.
- Risks/study notes: correctness hinges on the identity mappings set up earlier; both code and stack addresses must be reachable by 32-bit firmware. The trampoline exists partly to satisfy objtool.

## `sources/bpf-next/arch/x86/platform/efi/memmap.c`
- Purpose: EFI memory-map allocation, replacement, and entry-splitting helpers shared by x86 EFI code.
- Important symbols: `efi_memmap_alloc()`, `efi_memmap_install()`, `efi_memmap_split_count()`, and `efi_memmap_insert()`.
- Dependencies/config: memblock for early allocation, normal pages for late allocation, `efi.memmap` metadata, and EFI page-size alignment rules.
- Integration role: utility layer for safely growing or rewriting EFI memmaps, including attribute insertion over subranges.
- Risks/study notes: `efi_memmap_insert()` assumes the caller sized the destination buffer correctly, typically via `efi_memmap_split_count()`. Region splitting operates in EFI page units, so unaligned ranges are rejected/warned.
