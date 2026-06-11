## `sources/bpf-next/arch/x86/platform/efi/quirks.c`
Central x86 EFI quirk layer: variable-store safety (`EFI_MIN_RESERVE`, `efi_query_variable_store()`), boot-services memory reservation/freeing, config-table reuse for kexec, Quark capsule-header handling, and graceful shutdown of broken EFI runtime services on page fault. Key dependencies are global `efi` ops, EFI memmap helpers, `e820`, `memblock`, ACPI state, and x86 reboot/runtime glue; integration is early-boot and post-`SetVirtualAddressMap()` lifecycle management. Main risks are firmware-specific assumptions, destructive consequences if boot-services ranges are mis-tagged or freed incorrectly, and the intentional infinite sleep path in `efi_crash_gracefully_on_page_fault()` once runtime services are disabled.

## `sources/bpf-next/arch/x86/platform/efi/runtime-map.c`
Exports the EFI runtime memory map to sysfs as `runtime-map/<n>/` entries, each exposing descriptor fields (`type`, `phys_addr`, `virt_addr`, `num_pages`, `attribute`). It depends on `efi.memmap`, kobject/sysfs infrastructure, and `efi_kobj`; integration is read-mostly observability plus helper APIs `efi_get_runtime_map_*()` and `efi_runtime_map_copy()`. Risk is mostly lifetime/error-path handling around dynamic kobjects and the fact that the exported view is a snapshot of current `efi.memmap`.

## `sources/bpf-next/arch/x86/platform/geode/Makefile`
Build manifest for Geode platform support, wiring `CONFIG_GEODE_COMMON`, `CONFIG_ALIX`, `CONFIG_NET5501`, and `CONFIG_GEOS` to their board/helper objects. Integration role is purely Kbuild selection; study this first to see which board files share `geode-common.o`.

## `sources/bpf-next/arch/x86/platform/geode/alix.c`
Detects PC Engines ALIX boards via BIOS string scans or DMI, then registers a reset key and three GPIO LEDs through `geode-common`. Important symbols are `force`, BIOS signature offsets, `alix_present*()`, and `register_alix()`; dependencies include raw BIOS memory access, DMI, `is_geode()`, and the helper API in `geode-common.h`. Risk is heuristic board detection against fixed firmware layouts, with `force=1` bypassing safeguards.

## `sources/bpf-next/arch/x86/platform/geode/geode-common.c`
Shared factory for Geode GPIO-backed restart keys and LEDs using software nodes plus `gpio-keys-polled`/`leds-gpio` platform devices. Important pieces are the static software-node topology, `geode_create_restart_key()`, `geode_create_leds()`, and the `MAX_LEDS` cap; dependencies are generic GPIO/property/platform subsystems rather than board-specific code. Study note: `geode_create_restart_key()` must run before `geode_create_leds()` because it installs the shared `cs5535-gpio` software-node context.

## `sources/bpf-next/arch/x86/platform/geode/geode-common.h`
Small ABI header defining `struct geode_led` and the two init-time helper entry points. Integration role is to decouple board detection files from the software-node implementation; no hidden policy beyond “pin plus default_on”.

## `sources/bpf-next/arch/x86/platform/geode/geos.c`
DMI-based detector for Traverse Technologies GEOS boards, then registers one restart key and three LEDs via `geode-common`. Dependencies are light (`is_geode()`, DMI, shared helper API); risk is limited to exact-string DMI matching and silent no-op on near-miss firmware names.

## `sources/bpf-next/arch/x86/platform/geode/net5501.c`
Soekris net5501 detector that maps BIOS ROM, verifies `comBIOS`, scans known model offsets, and registers one LED plus reset key on success. Key symbols are `boards[]`, `net5501_present()`, and the fixed ROM region constants; dependencies are low-level ROM `ioremap()` and Geode helpers. Risk is fragile offset-based firmware matching and dependence on specific BIOS revisions listed in `boards[]`.

## `sources/bpf-next/arch/x86/platform/intel-mid/Makefile`
Build manifest for Intel MID, always linking `intel-mid.o` and `pwr.o` under `CONFIG_X86_INTEL_MID`. Integration note: platform setup and south-complex power management are split across those two objects.

## `sources/bpf-next/arch/x86/platform/intel-mid/intel-mid.c`
Early x86 platform override for Intel MID: rewires `x86_init`, disables legacy BIOS/MP probing, selects LAPIC-only timers, installs MID-specific power-off/reboot hooks, and enables dummy regulators via `regulator_has_full_constraints()`. Dependencies are x86 init tables, APIC/IRQ plumbing, ACPI reduced-hardware behavior, and SCU IPC; integration happens very early through `x86_intel_mid_early_setup()`. Risk is high coupling to boot CPU model/family and platform firmware expectations.

## `sources/bpf-next/arch/x86/platform/intel-mid/pwr.c`
PCI driver for Intel MID PWRMU, managing south-complex device power states through MMIO registers and SCU commands instead of plain PCI PMCSR writes. Important symbols are the PM register/bit macros, `mid_pwr_wait*()`, `intel_mid_pci_{set,get}_power_state()`, LSS mapping via vendor capability, and SoC-specific initial-state tables. Notable risk: `intel_mid_pci_set_power_state()` logs `ret` but always returns `0`, which hides failures from callers; also the logic is sensitive to shared-device cache accuracy and firmware command completion.

## `sources/bpf-next/arch/x86/platform/intel-quark/Makefile`
Build manifest for Intel Quark IMR support: `imr.o` under `CONFIG_INTEL_IMR`, optional `imr_selftest.o` under `CONFIG_DEBUG_IMR_SELFTEST`. Integration is explicit: selftest is separate and only compiled when requested.

## `sources/bpf-next/arch/x86/platform/intel-quark/imr.c`
Implements Intel Quark Isolated Memory Region management over IOSF-MBI: debugfs state dump, add/remove APIs, and boot-time cleanup/protection of the kernel text/rodata range. Key symbols are `struct imr_regs`, `imr_{read,write,is_enabled}`, `imr_add_range()`, `imr_remove_range()`, and `imr_fixup_memmap()`; dependencies are `iosf_mbi`, Quark CPU-ID matching, and `asm/imr.h` masks/constants. Visible risks include missing explicit bounds checks on IMR index use and overlap detection that checks only whether the requested range’s endpoints fall inside an existing IMR, not whether the new range completely covers an existing one.

## `sources/bpf-next/arch/x86/platform/intel-quark/imr_selftest.c`
Boot-time self-test for the IMR API, probing zero-sized allocations, overlap rejection, special cases at address 0, and add/remove sanity. It depends directly on exported `imr_add_range()`/`imr_remove_range()` and Quark CPU detection; integration is `device_initcall()` gated by matching CPU. Study note: the tests validate several overlap shapes but do not exercise the “new range fully contains old range” case visible in `imr.c`.

## `sources/bpf-next/arch/x86/platform/intel/Makefile`
Single-entry Kbuild file building `iosf_mbi.o` under `CONFIG_IOSF_MBI`. Integration note: this object is shared infrastructure consumed by Quark and other Intel SoC platform code in this manifest.

## `sources/bpf-next/arch/x86/platform/intel/iosf_mbi.c`
Global IOSF sideband mailbox driver plus PMIC I2C bus arbitration helpers and optional debugfs raw access. Important symbols are `iosf_mbi_{read,write,modify}()`, the singleton `mbi_pdev`, PMIC semaphore/arbitration state (`iosf_mbi_block_punit_i2c_access()` etc.), and the PCI ID table carrying semaphore addresses. Risks are global-singleton design, long polling/timeouts around PMIC semaphore ownership, and the need for exact notifier/QoS balancing to avoid hangs during concurrent P-Unit and kernel PMIC traffic.

## `sources/bpf-next/arch/x86/platform/iris/Makefile`
Minimal build file enabling `iris.o` under `CONFIG_X86_32_IRIS`. Integration role is straightforward legacy platform enablement.

## `sources/bpf-next/arch/x86/platform/iris/iris.c`
Standalone module that force-installs an Iris-specific `pm_power_off` callback which toggles a fixed I/O port sequence. Key symbols are `force`, the GIO port constants, `iris_probe()/iris_remove()`, and the tiny platform driver/device pair; dependencies are raw x86 port I/O and legacy `pm_power_off`. Risk is explicit: unless `force=1`, it refuses to arm; with `force=1`, detection is only a single input-port sanity check.

## `sources/bpf-next/arch/x86/platform/olpc/Makefile`
OLPC platform build manifest selecting core OFW/DT support, XO-1 PM/RTC/SCI pieces, and XO-1.5 SCI support behind separate configs. Study note: the split reflects firmware-generation differences, especially XO-1 vs XO-1.5 EC/SCI handling.

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-pm.c`
XO-1 power-management layer binding CS5536 PM registers to suspend-to-RAM and power-off flows, including the low-level OFW sleep entry helper `xo1_do_sleep()`. Dependencies are CS5536 register definitions, OLPC EC/board detection, platform resources, and the assembly wakeup path in `xo1-wakeup.S`; integration occurs once both PMS and ACPI resource providers are present. Risk is very hardware-specific register programming and dependence on the firmware trampoline entry stored in `ofw_bios_entry`.

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-rtc.c`
Registers a custom `rtc_cmos` platform device for XO-1, fills CMOS layout from MSRs, disables the legacy RTC path, and wires RTC wake to the XO-1 PM wake-mask helpers. Dependencies are OF device-tree presence (`olpc,xo1-rtc`), `olpc_xo1_pm_wakeup_*()`, RTC resources, and x86 platform legacy hooks. Study note: this is a glue layer, not an RTC implementation.

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-sci.c`
Large XO-1 SCI handler combining ACPI/CS5536 SCI interrupt setup, EC SCI queue draining, lid/ebook/power-button input devices, wakeup policy, and a sysfs `lid_wake_mode` knob. Key dependencies are CS5535 GPIO/PME routing, OLPC EC commands, input/power-supply subsystems, and suspend/resume callbacks. Risks are complex event ordering around lid inversion quirks, workqueue-vs-interrupt interactions, and manual GPIO/SCI routing state that is easy to desynchronize.

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo15-sci.c`
XO-1.5 SCI path implemented as an ACPI driver: installs a GPE handler, drains the EC SCI queue in work context, updates power-supply state, and exposes a sysfs `lid_wake_on_close` control via a custom ACPI method. Dependencies are ACPI namespace/methods, OLPC EC, workqueues, and power-supply notifiers. Risk is firmware contract sensitivity: `_GPE` lookup and `\\_SB.PCI0.LID.LIDW` must exist and behave as expected.

## `sources/bpf-next/arch/x86/platform/olpc/olpc.c`
Core OLPC platform detection and EC registration layer: verifies OFW presence, reads board revision from DT, installs XO-1 or XO-1.5 EC driver callbacks, registers platform devices, and optionally overrides PCI init on older XO-1 systems. Important symbols are `olpc_platform_info`, `olpc_xo1_ec_cmd()`, `platform_detect()`, and the two `olpc_ec_driver` instances. Risks are direct EC port protocol timing/retry behavior and early-board-revision branching that controls many later platform paths.

## `sources/bpf-next/arch/x86/platform/olpc/olpc_dt.c`
OLPC-specific OFW-to-Linux device-tree bridge using `of_pdt` callbacks backed by OFW CIF calls, plus firmware fixups that inject/augment battery, DCON, and RTC compatibility nodes based on board revision. Dependencies are `olpc_ofw()`, memblock early allocation, and OF/PDT infrastructure. Risk is that DT mutation is done by executing OFW interpreter strings, so failures are firmware-defined and only loosely validated.

## `sources/bpf-next/arch/x86/platform/olpc/olpc_ofw.c`
Low-level Open Firmware callback interface support: detects the OFW CIF pointer from boot params, reserves firmware memory, installs the OFW PDE into the kernel page tables, and serializes CIF calls with `ofw_lock`. Key symbols are `olpc_ofw_cif`, `setup_olpc_ofw_pgd()`, `__olpc_ofw()`, and `olpc_ofw_detect()`. Risks are obvious: direct cross-firmware calls in 32-bit protected mode, manual page-table grafting, and strict assumptions on CIF address placement.

## `sources/bpf-next/arch/x86/platform/olpc/xo1-wakeup.S`
Assembly suspend/resume trampoline for XO-1 STR: saves GDT/IDT/LDT/control/context registers, calls `xo1_do_sleep`, and reconstructs CPU state after OFW returns to `wakeup_start`. It integrates tightly with `save_processor_state()`/`restore_processor_state()` from x86 power code and the PM path in `olpc-xo1-pm.c`. Risk is architectural brittleness: no abstraction layer, exact register/control-register sequencing matters.

## `sources/bpf-next/arch/x86/platform/pvh/Makefile`
Kbuild for PVH boot support; marks `head.o` as non-standard and disables KASAN for this subdir. Integration note: both `enlighten.o` and the assembly entry stub are required under `CONFIG_PVH`.

## `sources/bpf-next/arch/x86/platform/pvh/enlighten.c`
Builds synthetic `boot_params` from Xen PVH `hvm_start_info`, including e820, cmdline, initrd, and ACPI RSDP propagation, while exposing `__weak` hooks for hypervisor-specific memory-map and Xen init logic. Dependencies are Xen headers, e820 layout, and boot protocol constants; integration is pre-`startup_{32,64}` bootparam construction. Study note: version-0 non-Xen PVH is explicitly unsupported and BUGs out.

## `sources/bpf-next/arch/x86/platform/pvh/head.S`
Position-independent PVH entry path for Xen guests, handling early GDT/stack setup, relocation math, optional long-mode enablement, temporary page-table fixups, copying `pvh_start_info`, and transfer to `startup_32` or `startup_64`. Important integration points are `pvh_start_info`, `pvh_bootparams`, `xen_prepare_pvh`, and Xen ELF notes declaring the entry ABI. Risk is extreme sensitivity to loader-provided register state and relocation correctness; this file is core binary-interface code.

## `sources/bpf-next/arch/x86/platform/scx200/Makefile`
Build manifest for NatSemi SCx200 support, always composing `scx200.o` from `scx200_32.o` under `CONFIG_SCx200`. No extra logic beyond module composition.

## `sources/bpf-next/arch/x86/platform/scx200/scx200_32.c`
PCI-based probe for SCx200/SC1100 bridge/XBus devices, exporting GPIO base/shadow/config helpers and configuration-block discovery. Key symbols are global `scx200_gpio_base`, `scx200_cb_base`, `scx200_gpio_shadow[]`, and `scx200_gpio_configure()` guarded by a mutex. Risks are singleton global state, fixed I/O resource ownership for the module lifetime, and no support for multiple independent instances.

## `sources/bpf-next/arch/x86/platform/ts5500/Makefile`
Single-object Kbuild entry enabling `ts5500.o` under `CONFIG_TS5500`. Integration is simple board-support inclusion.

## `sources/bpf-next/arch/x86/platform/ts5500/ts5500.c`
Board-support driver for TS-5500/TS-5400: validates BIOS signatures, reads fixed I/O configuration registers, exposes board options via sysfs, registers DIO child devices, LED control, and optional MAX197 ADC glue. Dependencies are BIOS shadow RAM access, fixed I/O ports, `platform_device`, LED classdev, and `max197` platform data. Risks are hard-coded legacy addresses/signatures and partial-init behavior where child device registration failures are downgraded to warnings.

## `sources/bpf-next/arch/x86/platform/uv/Makefile`
Kbuild manifest for SGI/HPE UV platform support: BIOS runtime calls, IRQ routing, RTC clock/timer, and NMI handling. Study note: this directory is tightly coupled to `asm/uv/*` hub/MMR APIs rather than generic x86 interfaces.

## `sources/bpf-next/arch/x86/platform/uv/bios_uv.c`
Wrapper layer around the UV EFI systab runtime callback, exporting many UV BIOS operations (SN info, watchlists, memprotect, VGA targeting, geo/topology queries). Key symbols are `uv_systab_phys`, `uv_systab`, `uv_bios_call*()`, and `uv_bios_init()`; dependencies include EFI runtime locking and UV systab layout/signature validation. Risk centers on runtime-firmware call availability and revision-dependent systab sizing/remapping.

## `sources/bpf-next/arch/x86/platform/uv/uv_irq.c`
Implements a UV-specific IRQ domain on top of the x86 vector domain, programming per-interrupt hub MMRs to steer MSI-like interrupts to chosen CPUs. Important pieces are `struct uv_irq_2_mmr_pnode`, `uv_program_mmr()`, domain alloc/free/activate hooks, and exported `uv_setup_irq()`/`uv_teardown_irq()`. Visible risk: `uv_domain_deactivate()` computes a masked route entry locally but then calls `uv_program_mmr()`, which rebuilds an unmasked entry from `irq_cfg`; the intended masking effect is not actually applied in this file.

## `sources/bpf-next/arch/x86/platform/uv/uv_nmi.c`
Complex UV system-NMI framework supporting hubbed and hubless machines, NMI-source detection, cross-CPU rendezvous, optional pinging of missing CPUs, stack/IP dumps, kdump, KDB/KGDB entry, and health checks. Key configuration is via many module params (`action`, delays, PCH/NMI enable knobs, debug counters); core dependencies are UV MMRs/PCH GPIO MMIO, APIC NMI handlers, kgdb/kexec, and per-CPU/per-node state. Risks are high: busy-wait/atomic state-machine complexity, firmware/platform variance between UV generations, and subtle interactions with perf-generated NMIs.

## `sources/bpf-next/arch/x86/platform/uv/uv_time.c`
UV RTC clocksource plus optional clockevent implementation using hub RTC comparators and per-blade timer queues. Important symbols are `clocksource_uv`, `clock_event_device_uv`, `blade_info`, `uv_rtc_set_timer()/unset_timer()`, and the boot param `uvrtcevt`; dependencies are UV global/local MMR access and x86 platform IPI callback plumbing. Risk is concurrency-heavy timer reprogramming across blades and reliance on exact comparator/IPI semantics.

## `sources/bpf-next/arch/x86/power/Makefile`
Power-management build rules: disable stack protector for `cpu.o`, strip LTO for restore-safety, and select suspend/hibernation objects by config and bitness. Integration note: comments document toolchain constraints around resume code generation, which are ABI-relevant.

## `sources/bpf-next/arch/x86/power/cpu.c`
Core suspend/hibernate CPU-context save/restore path, including descriptor tables, control registers, FPU state boundaries, model-specific MSR save/restore, BSP-online checks, and platform-specific MSR quirk registration. Important symbols are `saved_context`, `save_processor_state()/restore_processor_state()`, `msr_build_context()`, and the DMI/CPUID tables for extra MSR preservation. Risks are ordering-sensitive restore logic (`GS_BASE`, FRED, TR/LDT, microcode, saved MSRs) and quirk accumulation across callbacks.

## `sources/bpf-next/arch/x86/power/hibernate.c`
Architecture-specific hibernation header handling and restore-code relocation shared by 32/64-bit paths. Key symbols are `restore_jump_address`, `restore_cr3`, `compute_e820_crc32()`, `arch_hibernation_header_{save,restore}()`, and `relocate_restore_code()`; dependencies include firmware e820 consistency and page-table editing helpers. Risk is correctness of CR3/PCID handling and the e820 checksum gate, which intentionally rejects resume on memory-map mismatch.

## `sources/bpf-next/arch/x86/power/hibernate_32.c`
Builds temporary 32-bit resume page tables from resume-safe pages, maps kernel text for the final jump, maps low memory physically, and then invokes `restore_image()`. Dependencies are 32-bit paging mode details, `get_safe_page()`, and `restore_jump_address/jump_address_phys`. Study note: it opportunistically uses large pages when `X86_FEATURE_PSE` is present.

## `sources/bpf-next/arch/x86/power/hibernate_64.c`
Creates temporary 64-bit mappings for both the final kernel-text jump and the direct map across all `pfn_mapped[]` ranges, then relocates restore code and calls `restore_image()`. Dependencies are 4- vs 5-level paging helpers, `kernel_ident_mapping_init()`, and resume-safe page allocation. Risk is entirely page-table correctness; failures are fatal once image restore starts.

## `sources/bpf-next/arch/x86/power/hibernate_asm_32.S`
32-bit suspend/restore assembly: saves GP registers/flags and CR3 on suspend, switches to temp page tables, copies page-backup entries (`restore_pblist`), and jumps into the image kernel’s `restore_registers`. Integration is tight with `saved_context`, `restore_cr3`, and the C-side hibernation flow. Risk is explicit in comments: no stack/non-nosave reliance during the copy loop.

## `sources/bpf-next/arch/x86/power/hibernate_asm_64.S`
64-bit counterpart to the hibernation assembly path, preserving full pt-regs state, switching CR3/CR4 safely, copying page-backup entries with `rep movsq`, and returning into the restored kernel’s `restore_registers`. It depends on `saved_context` layout offsets and the relocated restore stub. Study note: TLB/global-page handling is explicit around CR4.PGE toggling.

## `sources/bpf-next/arch/x86/purgatory/Makefile`
Build rules for the standalone kexec purgatory binary, including custom compiler/linker flags, removal of LTO/PGO/ftrace/stack protector/CFI/retpoline features, and creation of both relocatable (`purgatory.ro`) and check (`purgatory.chk`) outputs. This is binary-tooling critical: the file documents why normal kernel codegen assumptions are invalid for kexec purgatory.

## `sources/bpf-next/arch/x86/purgatory/entry64.S`
Final 64-bit handoff stub used by purgatory: loads a flat GDT, restores data segments, switches to a prebuilt stack, loads target registers from `entry64_regs`, and jumps to the target RIP. Dependencies are the purgatory-populated register block and flat-segmentation assumptions. Risk is ABI strictness: if register block contents are wrong, there is no fallback path.

## `sources/bpf-next/arch/x86/purgatory/kexec-purgatory.S`
Assembler wrapper that embeds `purgatory.ro` verbatim into a symbolized `.rodata` blob and exports its size. Integration role is packaging the standalone purgatory image into the kernel for kexec loaders.

## `sources/bpf-next/arch/x86/purgatory/purgatory.c`
C payload run between kernels: computes SHA-256 across configured `purgatory_sha_regions[]` and halts forever on mismatch, otherwise returns to continue handoff. Dependencies are the embedded digest/region metadata, in-tree SHA256 code, and minimal string/mem helpers from the compressed boot code. Study note: `warn()` is stubbed only to satisfy reused helper objects.

## `sources/bpf-next/arch/x86/purgatory/setup-x86_64.S`
Entry point for x86_64 purgatory: sets up a flat GDT and a private stack, calls `purgatory()` for digest verification, then jumps to `entry64` for register-based transfer. Integration is the narrow bridge between checksum verification and the final machine-state jump.

## `sources/bpf-next/arch/x86/purgatory/stack.S`
Defines a page-aligned data-section stack for the loaded kernel handoff. It is simple but ABI-relevant because purgatory cannot depend on the previous kernel’s stack memory surviving unchanged.

## `sources/bpf-next/arch/x86/ras/Kconfig`
Defines the `RAS_CEC` correctable-error collector and optional `RAS_CEC_DEBUG`, with hard dependencies on x86 MCE, memory failure, and debugfs. Integration role is policy/config only; the help text makes clear the feature is only meaningful on ECC-capable hardware with DRAM ECC enabled.

## `sources/bpf-next/arch/x86/realmode/Makefile`
Build rules for the x86 realmode payload: disables KASAN/KCSAN, builds `init.o` and `rmpiggy.o`, and recursively produces `rm/realmode.bin` for embedding. This is build-pipeline glue for the 16-bit/realmode binary, not runtime logic, but it is important for tracing how the boot-time realmode blob is packaged.
