## `sources/bpf-next/arch/powerpc/perf/power6-pmu.c`
Purpose: POWER6 PMU backend for perf; validates raw event encodings, derives MMCR0/MMCR1/MMCRA programming, exposes generic/cache event mappings, and registers the PMU only on `PVR_POWER6`.
Key symbols/config: POWER6 raw-event bitfield macros (`PM_PMC_SH`, `PM_UNIT_SH`, `PM_LLA`, `PM_BUSEVENT_MSK`), marked-instruction lookup tables, `p6_compute_mmcr()`, `p6_get_constraint()`, `p6_get_alternatives()`, `power6_pmu`.
Dependencies/integration: relies on `internal.h` PMU framework (`struct power_pmu`, `register_power_pmu`, MMCR/MMCRA flags), perf core enums, and SPR/PVR helpers from PowerPC asm headers.
Risks/study notes: much of correctness is table-driven and architecture-specific; conflicts are rejected via resource/byte-lane checks, limited PMC5/6 events are special-cased, and marked-instruction detection depends on subtle direct/bus-event decoding.

## `sources/bpf-next/arch/powerpc/perf/power7-events-list.h`
Purpose: macro-expanded catalog of POWER7 raw PMU events used both for enum generation and sysfs event attribute generation.
Key symbols/config: repeated `EVENT(name, code)` entries; notable classes include generic perf events, marked events, LSU/L2/L3/cache/TLB/branch events, and run-state variants.
Dependencies/integration: intended to be included multiple times with different `EVENT` macro definitions; consumed by `power7-pmu.c` for enum values, attribute definitions, and event lists.
Risks/study notes: this file is pure data, but name/code mismatches would silently poison user-visible ABI and PMU setup; inclusion discipline matters because the file assumes `EVENT` is predefined.

## `sources/bpf-next/arch/powerpc/perf/power7-pmu.c`
Purpose: POWER7 PMU driver that decodes 20-bit raw events, computes constraints/MMCR programming, exposes sysfs `events`/`format`, and registers for POWER7/POWER7+.
Key symbols/config: `PM_*` and `MMCR1_*` bitfield macros, inclusion-generated event enum, `power7_get_constraint()`, `power7_get_alternatives()`, `power7_marked_instr_event()`, `power7_compute_mmcr()`, `power7_pmu`.
Dependencies/integration: uses `power7-events-list.h` as the single event source, exports generic and cache event tables to perf, and sets `PPMU_SIAR_VALID` only for `PVR_POWER7p`.
Risks/study notes: alternatives are limited but important for schedulability; only PMC1-4 get programmed through MMCR1, L2 events must share `L2SEL`, and marked-instruction logic is encoded as heuristic switches on `psel/unit`.

## `sources/bpf-next/arch/powerpc/perf/power8-events-list.h`
Purpose: curated POWER8 event list used for enum/sysfs generation, including generic perf aliases, cache events, marked-event alternates, and `MEM_ACCESS`.
Key symbols/config: `EVENT()` lines for generic events, load/store/cache/TLB/branch counters, `_ALT` alternatives, and `MEM_ACCESS` as a special profiling event using marked instruction completion.
Dependencies/integration: included by `power8-pmu.c` with different macro expansions; event names become user-visible via sysfs.
Risks/study notes: this is ABI-relevant data; alternate encodings are explicitly named because higher-level code depends on them for schedule flexibility and memory profiling.

## `sources/bpf-next/arch/powerpc/perf/power8-pmu.c`
Purpose: POWER8 PMU registration and perf integration built on shared ISA 2.07 helpers, plus POWER8-specific event alternatives and BHRB filtering.
Key symbols/config: imports event enum from `power8-events-list.h`, defines MMCRA BHRB/IFM bits, documents full raw-event encoding layout, `power8_get_alternatives()`, `power8_bhrb_filter_map()`, `power8_config_bhrb()`, `power8_pmu`.
Dependencies/integration: leans on `isa207-common.h` for constraint/MMCR/mem-data logic, exposes `isa207_pmu_format_group`, generic/cache sysfs event attributes, and enables EBB via `cpu_user_features2`.
Risks/study notes: most heavy lifting is shared, so POWER8-specific behavior is concentrated in alternatives and branch-history filtering; unsupported branch sample filters return `-1`, and PMAO bug handling is only informational here.

## `sources/bpf-next/arch/powerpc/perf/power9-events-list.h`
Purpose: POWER9 event catalog for enum/sysfs generation, including generic/cache events, alternate encodings, blacklisted errata-sensitive events, and memory-load/store sampling events.
Key symbols/config: `PM_LD_MISS_L1_FIN` vs `PM_LD_MISS_L1`, run-state alternates, blacklisted event constants, and `MEM_LOADS`/`MEM_STORES` raw encodings embedding threshold/sampling bits.
Dependencies/integration: consumed by `power9-pmu.c` for enum creation and exported perf attributes.
Risks/study notes: unlike earlier lists, this one intentionally includes events later blocked by silicon revision logic; the distinction between finish-counted and alternate miss events matters for generic perf mappings.

## `sources/bpf-next/arch/powerpc/perf/power9-pmu.c`
Purpose: POWER9 PMU driver using ISA 2.07 common code plus POWER9-specific format exposure, event blacklists by chip revision, and extended register capability.
Key symbols/config: POWER9 raw encoding documentation, event enum inclusion, blacklist arrays `p9_dd21_bl_ev`/`p9_dd22_bl_ev`, `power9_check_attr_config()`, BHRB helpers, detailed `PMU_FORMAT_ATTR` breakdown for `config:0-51`, `power9_pmu`.
Dependencies/integration: depends on `isa207-common.h`, exports generic/cache/memory events, sets `PERF_REG_EXTENDED_MASK`, and uses PVR config/minor revision to choose blacklists before `register_power_pmu()`.
Risks/study notes: revision gating is central; unsupported sample-mode nibble `0xC` is rejected, cache PMC4 group constraints are enforced through `group_constraint_mask/val`, and blacklist omissions would create silent bad-event exposure on affected silicon.

## `sources/bpf-next/arch/powerpc/perf/ppc970-pmu.c`
Purpose: PMU backend for PPC970-family CPUs with 8 counters, older MMCR layout, mixed direct/bus/decode/add events, and generic/cache mappings.
Key symbols/config: PPC970 event/MMCR bitfield macros, `direct_marked_event[]`, `unit_cons[][]`, `p970_get_constraint()`, `p970_compute_mmcr()`, `ppc970_pmu`.
Dependencies/integration: uses `internal.h` PMU framework, older 970-specific MMCR0/MMCR1 programming, and generic perf hardware/cache tables.
Risks/study notes: resource assignment is more complex than newer chips because PMC groups, TTM muxes, byte lanes, and SPCSEL all interact; direct event disable uses `PMCxSEL=0x08`, and marked-instruction detection spans both direct and bus events.

## `sources/bpf-next/arch/powerpc/perf/req-gen/_begin.h`
Purpose: bootstrap header for the request-generation macro system; defines include-time helpers and canonical begin/end generated-header names.
Key symbols/config: `CAT2_STR`, `I(...)`, `REQ_GEN_PREFIX`, `REQUEST_BEGIN`, `REQUEST_END`.
Dependencies/integration: meant to be included by request-definition headers that later include generated helpers from `req-gen/_request-begin.h` and `_request-end.h`.
Risks/study notes: macro namespace is intentionally global and later cleaned up by `_end.h`; ordering matters.

## `sources/bpf-next/arch/powerpc/perf/req-gen/_clear.h`
Purpose: macro hygiene helper that undefines generator callback macros before redefining them for another pass.
Key symbols/config: undefines `__field_`, `__count_`, `__array_`, `REQUEST_`.
Dependencies/integration: repeatedly included by `req-gen/perf.h` between generation passes.
Risks/study notes: essential for multi-pass inclusion; missing one undef would cause subtle macro capture across passes.

## `sources/bpf-next/arch/powerpc/perf/req-gen/_end.h`
Purpose: final cleanup for request-generation preprocessor state.
Key symbols/config: undefines `REQ_GEN_PREFIX`, `REQUEST_BEGIN`, `REQUEST_END`.
Dependencies/integration: pairs with `_begin.h` to scope the request-generation include protocol.
Risks/study notes: tiny but important for keeping later includes from inheriting generator state.

## `sources/bpf-next/arch/powerpc/perf/req-gen/_request-begin.h`
Purpose: per-request wrapper macros that inject current request metadata (`REQUEST_NAME`, `REQUEST_NUM`, `REQUEST_IDX_KIND`) into generic field/count/array handlers.
Key symbols/config: `REQUEST(r_contents)`, `__field`, `__array`, `__count`.
Dependencies/integration: expects the three `REQUEST_*` metadata macros to be predefined by the including request file.
Risks/study notes: this is the core adapter layer between declarative request descriptions and multi-pass code generation; it is fragile to naming/order mistakes.

## `sources/bpf-next/arch/powerpc/perf/req-gen/_request-end.h`
Purpose: cleanup counterpart to `_request-begin.h` for per-request macro definitions.
Key symbols/config: undefines `REQUEST`, `__field`, `__array`, `__count`, and request metadata macros.
Dependencies/integration: closes each generated request-definition scope.
Risks/study notes: protects later request blocks from leaking previous request identity.

## `sources/bpf-next/arch/powerpc/perf/req-gen/perf.h`
Purpose: main generator for perf-facing request ABI: request enums, BE-typed structs, offset assertions, PMU event attributes, and event attribute arrays from a declarative request file.
Key symbols/config: compile-time requirements `REQUEST_FILE/NAME_LOWER/NAME_UPPER`, BE type mapping macros, multi-pass `REQUEST_`/`__field_`/`__count_`/`__array_` expansions, `*_assert_offsets_correct()`, `hv_gpci_event_attrs_v6`, `hv_gpci_event_attrs`.
Dependencies/integration: depends on perf sysfs attribute macros, `COUNTER_INFO_VERSION_CURRENT`, and request definition files that use the request-generator protocol.
Risks/study notes: this is ABI-sensitive metaprogramming; field offsets are verified with `BUILD_BUG_ON`, only `__count` fields become sysfs event attributes, and versioned event-array generation explicitly drops deprecated events for counter-info >= 0x8.

## `sources/bpf-next/arch/powerpc/perf/vpa-dtl.c`
Purpose: perf PMU exposing hypervisor Dispatch Trace Log data as AUX-buffer samples for shared LPAR systems.
Key symbols/config: DTL event codes (`DTL_CEDE/PREEMPT/FAULT/ALL`), `struct vpa_dtl`, `struct vpa_pmu_buf`, `vpa_dtl_dump_sample_data()`, hrtimer polling path, AUX setup/free hooks, `vpa_dtl_pmu`.
Dependencies/integration: gated by `CONFIG_PPC_SPLPAR`, depends on `asm/dtl.h`, hypervisor VPA/DTL registration (`register_dtl`, `lppaca_of`), perf AUX APIs, and shared `dtl_access_lock`.
Risks/study notes: correctness depends on lock/refcount discipline and ring-buffer accounting; no overflow interrupt exists so polling cadence matters, AUX header embeds boot timebase/frequency once, and buffer wrap/full handling is custom and worth tracing carefully.

## `sources/bpf-next/arch/powerpc/perf/vpa-pmu.c`
Purpose: simple perf PMU for VPA-based virtualization counters such as L1<->L2 context-switch latency and aggregated L2 runtime.
Key symbols/config: event IDs `L1_TO_L2_CS_LAT`, `L2_TO_L1_CS_LAT`, `L2_RUNTIME_AGG`, custom sysfs show helper, `get_counter_data()`, `vpa_pmu_add/read/del`, `vpa_pmu`.
Dependencies/integration: depends on KVM HV helpers (`kvmhv_get_*`, `kvmhv_set_l2_counters_status`), only supports counting mode, and registers as `vpa_pmu` on PowerVM LPAR hosts, not guests.
Risks/study notes: `read()` accumulates deltas from `prev_count` but does not refresh `prev_count`, so repeated reads appear suspect from this snippet alone; counter enable/disable is CPU-local and tied to add/del rather than full multiplexed scheduling.

## `sources/bpf-next/arch/powerpc/platforms/44x/44x.h`
Purpose: small platform header exposing AS1 I/O helpers and a few GPIO register offsets shared by 44x board code.
Key symbols/config: `as1_readb()`, `as1_writeb()`, `GPIO0_OSRH`, `GPIO0_TSRH`, `GPIO0_ISR1H`.
Dependencies/integration: implemented by `misc_44x.S`, consumed by board files such as `canyonlands.c`.
Risks/study notes: minimal surface, but the helpers imply MMU/MSR address-space switching semantics that matter for low-level device access.

## `sources/bpf-next/arch/powerpc/platforms/44x/Kconfig`
Purpose: configuration matrix for 44x/47x boards, SoC feature selects, GPIO/PCI support, and a 476FPE linker erratum workaround.
Key symbols/config: board configs (`EBONY`, `CANYONLANDS`, `FSP2`, `AKEBONO`, etc.), common selects (`PPC44x_SIMPLE`, `PPC4xx_PCI_EXPRESS`, `PCI_MSI`, IBM EMAC variants), CPU configs (`440EP`, `460EX`, `476FPE`), `476FPE_ERR46`.
Dependencies/integration: drives `Makefile` object selection and broader kernel feature enablement through `select`.
Risks/study notes: many board symbols encode hidden architectural assumptions via `select`; the erratum option explicitly depends on linker support and only matters for module builds.

## `sources/bpf-next/arch/powerpc/platforms/44x/Makefile`
Purpose: build manifest for 44x platform objects, with conditional inclusion by Kconfig symbols.
Key symbols/config: always-built core objects (`misc_44x.o`, `machine_check.o`, `uic.o`, `soc.o`), conditional board/platform objects (`ppc44x_simple.o`, `canyonlands.o`, `fsp2.o`, `pci.o`, `gpio.o`, `cpm.o`, `hsta_msi.o`).
Dependencies/integration: mirrors Kconfig feature splits and selects platform support code into the architecture build.
Risks/study notes: object inclusion order is mostly conventional, but `idle.o` is suppressed when `CONFIG_PPC4xx_CPM=y`, indicating CPM replaces the generic 44x idle path.

## `sources/bpf-next/arch/powerpc/platforms/44x/canyonlands.c`
Purpose: Canyonlands board support, including OF bus population, PCI resource reassignment policy, and a USB PHY reset/mux fixup via BCSR and GPIO.
Key symbols/config: `ppc460ex_of_bus`, `ppc460ex_canyonlands_fixup()`, `BCSR_USB_EN`, machine descriptor `define_machine(canyonlands)`.
Dependencies/integration: uses OF lookup/iomap, GPIO register offsets from `44x.h`, `uic_*` IRQ setup, and `ppc4xx_reset_system`.
Risks/study notes: fixup path has manual remap/unmap/error handling and board-specific magic constants; it manipulates hardware sequencing directly, so DT compatible matching must be exact.

## `sources/bpf-next/arch/powerpc/platforms/44x/cpm.c`
Purpose: 4xx clock/power-management driver handling idle modes, optional doze sysfs control, and suspend/standby using CPM DCR registers.
Key symbols/config: `struct cpm`, idle modes `wait/doze`, `cpm_set()`, `cpm_idle_wait()`, `cpm_idle_sleep()`, sysfs `idle` attribute, suspend ops, `powersave=off` boot param.
Dependencies/integration: depends on OF `ibm,cpm` node/DCR resources, hooks `ppc_md.power_save`, and conditionally registers suspend ops.
Risks/study notes: behavior is heavily DT-driven (`unused-units`, `idle-doze`, `standby`, `suspend`); DCR register order differs across SoCs and is inferred from `er-offset`, so bad DT data would break power management.

## `sources/bpf-next/arch/powerpc/platforms/44x/ebony.c`
Purpose: Ebony board support with simple OF device probing, RTC instantiation, PCI resource reassignment, and machine descriptor setup.
Key symbols/config: `ebony_of_bus`, `ebony_device_probe()`, `ebony_probe()`, `define_machine(ebony)`.
Dependencies/integration: uses OF platform bus probing, `of_instantiate_rtc()`, UIC IRQ tree, and 4xx restart path.
Risks/study notes: intentionally minimal; most platform behavior is delegated to generic 44x infrastructure and DT description.

## `sources/bpf-next/arch/powerpc/platforms/44x/fsp2.c`
Purpose: FSP-2 board support with aggressive machine-check/error-interrupt diagnostics, low-level DCR/L2/CMU setup, and platform bring-up.
Key symbols/config: IRQ-compatible strings (`FSP2_*`), diagnostic dump helpers (`l2regs()`, `show_plbopb_regs()`), multiple fatal IRQ handlers, `critical_irq_setup()`, `fsp2_probe()`, `fsp2_irq_init()`.
Dependencies/integration: depends on dense DCR/L2/CMU register definitions from `fsp2.h`, OF IRQ mapping, UIC, and machine descriptor wiring.
Risks/study notes: most handlers `panic()` after logging; bring-up code toggles numerous SoC-specific error masks and workarounds, so this file is strongly tied to exact silicon/documentation.

## `sources/bpf-next/arch/powerpc/platforms/44x/fsp2.h`
Purpose: hardware register definition header for FSP2/476fpe platform internals: CMU, PLB bridges, L2 controller, DDR controller, and helper access macros.
Key symbols/config: large sets of `DCRN_*`, `L2*`, `CMUN_*`, DDR scrub/ECC constants, CRCS bitfields, macros `mtcmu/mfcmu/mtl2/mfl2`.
Dependencies/integration: consumed by `fsp2.c` and any other low-level FSP2 code needing DCR/L2 indirect register access.
Risks/study notes: pure register ABI surface; duplicate-looking constants and dense magic numbers make it easy to misprogram hardware if documentation alignment drifts.

## `sources/bpf-next/arch/powerpc/platforms/44x/gpio.c`
Purpose: OF platform GPIO driver for PPC4xx SoCs with 32 GPIOs per controller.
Key symbols/config: `struct ppc4xx_gpio` register layout, `struct ppc4xx_gpio_chip`, `ppc4xx_gpio_get/set/dir_in/dir_out`, OF match `"ibm,ppc4xx-gpio"`.
Dependencies/integration: uses big-endian MMIO helpers, gpiolib `gpio_chip`, OF iomap, and registers at `arch_initcall`.
Risks/study notes: direction code explicitly reprograms mux bits (`OSR/TSR`) based on GPIO index halves; no IRQ support here, and correctness depends on the struct layout matching the hardware block exactly.

## `sources/bpf-next/arch/powerpc/platforms/44x/hsta_msi.c`
Purpose: MSI backend for 4xx systems where HSTA generates interrupts on aligned MMIO writes.
Key symbols/config: global `struct ppc4xx_hsta_msi`, `hsta_setup_msi_irqs()`, `hsta_teardown_msi_irqs()`, bitmap allocation, OF match `"ibm,hsta-msi"`.
Dependencies/integration: plugs into PHB `controller_ops`, uses `msi_bitmap`, OF IRQ parsing, PCI MSI message programming, and a dedicated HSTA MMIO resource.
Risks/study notes: implementation is singleton/global, so multiple controllers are not represented independently here; teardown assumes every associated IRQ maps back through `irq_map`, enforced with `BUG_ON`.

## `sources/bpf-next/arch/powerpc/platforms/44x/idle.c`
Purpose: fallback 44x idle implementation that enters wait state unless overridden by `idle=spin`.
Key symbols/config: `ppc44x_idle()`, `ppc44x_idle_init()`, early param `idle_param()`, global `mode_spin`.
Dependencies/integration: installs `ppc_md.power_save` at `arch_initcall` unless CPM or boot parameters replace it.
Risks/study notes: very small but architecture-critical; CPM build disables this object entirely, and the boot-param path nulls `power_save` to force spin-idle.

## `sources/bpf-next/arch/powerpc/platforms/44x/iss4xx.c`
Purpose: ISS 4xx simulator / PPC47x platform support with dynamic interrupt-controller selection and SMP spin-table bring-up.
Key symbols/config: `iss4xx_of_bus`, `iss4xx_init_irq()`, optional MPIC path, SMP helpers `smp_iss4xx_setup_cpu()` / `smp_iss4xx_kick_cpu()`, `iss_smp_ops`, `define_machine(iss4xx)`.
Dependencies/integration: depends on OF interrupt-controller discovery, UIC/MPIC support, MMU feature checks, and `cpu-release-addr` spin tables for secondary CPUs.
Risks/study notes: top-level IRQ-controller detection is runtime/DT-based; SMP boot assumes linear mapping of the spin table and only supports the spin-table method.

## `sources/bpf-next/arch/powerpc/platforms/44x/machine_check.c`
Purpose: machine-check handlers for 4xx, 440A, and optionally 47x cores, mainly logging and clearing ESR/MCSR status.
Key symbols/config: `machine_check_4xx()`, `machine_check_440A()`, `machine_check_47x()`, ESR/MCSR bit checks, `flush_instruction_cache()` on I-cache parity errors.
Dependencies/integration: invoked by low-level exception paths elsewhere in the architecture code.
Risks/study notes: handlers are diagnostic, not recovery-oriented; they clear latched status bits and often just print, so survivability depends on caller policy.

## `sources/bpf-next/arch/powerpc/platforms/44x/misc_44x.S`
Purpose: tiny assembly helpers for AS1 byte accesses by temporarily switching MSR address-space state.
Key symbols/config: `_GLOBAL(as1_readb)`, `_GLOBAL(as1_writeb)`, MSR save/restore around `lbz`/`stb`.
Dependencies/integration: declared in `44x.h`, used by low-level board code needing AS1-space MMIO access.
Risks/study notes: very timing/order sensitive; `sync`/`isync` barriers are part of the functional contract.

## `sources/bpf-next/arch/powerpc/platforms/44x/pci.c`
Purpose: large 4xx PCI/PCI-X/PCIe host bridge implementation covering bridge probing, OF range parsing, DMA window setup, outbound/inbound window programming, config-space access, and multiple SoC-specific PCIe init sequences.
Key symbols/config: `ppc4xx_parse_dma_ranges()`, PCI/PCI-X PMM/POM/PIM configuration helpers, `ppc4xx_pciex_port`/`ppc4xx_pciex_hwops`, per-SoC PCIe init blocks (`440SPe`, `460EX`, `460SX`, `APM821xx`, `476FPE`), custom PCIe `pci_ops`, `ppc4xx_pci_find_bridges()`.
Dependencies/integration: depends heavily on `pci.h` register definitions, OF resources, DCR/SDR access, Linux PCI host bridge framework, and platform bus init ordering.
Risks/study notes: this is the densest file in the subset; bridge setup is highly SoC-specific, some mappings are intentionally fixed-size or DT-assumption-heavy, and config reads suppress machine checks around absent devices. DMA-window validation is strict because bounce buffering is not supported here.

## `sources/bpf-next/arch/powerpc/platforms/44x/pci.h`
Purpose: register/macro definition header for 4xx PCI, PCI-X, and PCIe host bridge logic.
Key symbols/config: complete register offsets for `PCIX0_*`, `PCIL0_*`, PCIe DCR/SDR/UTL/config-space blocks, bit definitions (`GPL_DMER_MASK_DISA`, `PESDRx_RCSSET_*`, `PECFG_*`), and enums for port type/link width.
Dependencies/integration: consumed by `pci.c` and effectively defines the binary interface to several 4xx bridge implementations.
Risks/study notes: pure hardware-contract layer; many constants are SoC-family-specific variants of similar blocks, so mixing the wrong compatible/init path with these definitions would misprogram hardware.
