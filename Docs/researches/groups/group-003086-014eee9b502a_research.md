## `sources/bpf-next/drivers/platform/x86/intel/pmc/arl.c`
Purpose: Arrow Lake platform description layer for `intel_pmc_core`. It contributes Arrow Lake-specific register maps, telemetry GUID selection, PCI device D3 fixups, and `pmc_dev_info` instances for regular and H/U variants.

Important symbols/configuration:
- `ARL_LPM_REG_INDEX[]`: per-mode PMT telemetry register indices used by `pmc_core_pmt_get_lpm_req()`.
- `arl_socs_reg_map` and `arl_pchs_reg_map`: full SoC-S and PCH-S `pmc_reg_map` descriptions, including PFEAR, LTR, LPM, residency, latch, and telemetry GUID offsets.
- `arl_pmc_info_list[]`: SSRAM device-ID to regmap dispatch for IOEP / SOCS / PCHS / SOCM PMCs.
- `arl_pmc_dev` vs `arl_h_pmc_dev`: select PMC PCI function, default primary map, DMU GUIDs, and init/resume hooks.

Dependencies:
- Heavy reuse of shared constants/types from `core.h`.
- Reuses Meteor Lake maps such as `mtl_socm_*` and `mtl_ioep_reg_map`.
- Runtime hooks call `generic_core_init()`, `cnl_suspend()`, `cnl_resume()`, `pmc_core_pmt_get_lpm_req()`, and `pmc_core_set_device_d3()` from `core.c`.

Integration role:
- Selected by `intel_pmc_core_ids[]` in `core.c` for Arrow Lake CPUs.
- Supplies SSRAM-aware multi-PMC layout and PMT telemetry GUIDs so core code can expose debugfs state and low-power requirements across dies.

Risks:
- Several maps mix Arrow Lake-local arrays with reused Meteor Lake arrays; correctness depends on identical bit layout assumptions.
- `arl_pchs_reg_map` reuses `ext_arl_socs_pfear_map` and `ARL_SOCS_PPFEAR_NUM_ENTRIES`, so PFEAR compatibility is assumed rather than independently described here.
- D3 fixups act only on unbound PCI devices; if firmware or later drivers depend on these devices staying active, suspend behavior becomes platform-sensitive.

Study notes:
- This file is mostly declarative data. The main logic is the D3 fixup and init/resume wrappers.
- Arrow Lake H/U differs mainly by `pci_func`, default map, DMU GUID list, and PCI IDs sent to `pmc_core_set_device_d3()`.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/cnp.c`
Purpose: Cannon Lake PCH platform support and shared suspend/resume policy used by several later Intel client PMC variants.

Important symbols/configuration:
- `cnp_pfear_map`, `cnp_slps0_dbg_maps`, `cnp_ltr_show_map`, `cnp_reg_map`: baseline Cannon Lake register descriptions used directly and inherited by later platforms.
- `disable_c1_auto_demote()` / `restore_c1_auto_demote()`: per-CPU MSR save/restore around suspend.
- `cnl_suspend()` / `cnl_resume()`: shared low-power quirk handlers; suspend forces GBE LTR ignore at index `3`, resume restores it.

Dependencies:
- Uses `on_each_cpu()`, `pm_suspend_via_firmware()`, and MSR accessors from Linux core headers.
- Calls shared helpers `pmc_core_send_ltr_ignore()` and `pmc_core_resume_common()`.

Integration role:
- `cnp_pmc_dev` is a simple `pmc_dev_info` used directly for Cannon Lake and by CPU-ID aliases in `core.c`.
- `cnl_suspend`/`cnl_resume` are reused by Tiger Lake, Meteor Lake, Arrow Lake, Lunar Lake, Panther Lake, and Wildcat Lake descriptors.

Risks:
- C1 auto-demotion handling assumes online CPU mask remains stable during suspend/resume; the comment explains that user space freeze makes this safe, but the assumption is central.
- Hard-coded LTR index `3` encodes platform knowledge that GBE blocks PC10.

Study notes:
- This file is both a platform map and a policy library for later platforms.
- The suspend logic is less about PMC register decoding and more about coordinating CPU MSRs plus PMC LTR-ignore state.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/core.c`
Purpose: Main Intel PMC core driver. It probes the platform PMC device, maps register spaces, integrates SSRAM/PMT telemetry, exposes debugfs/sysfs views, manages suspend/resume accounting, and dispatches to platform-specific regmaps/hooks.

Important symbols/configuration:
- Low-level MMIO helpers: `pmc_core_reg_read()`, `pmc_core_reg_write()`, `pmc_core_reg_read_byte()`.
- Sysfs: `etr3` attribute with lock-aware visibility; writes only permit `ETR3_CF9GR`.
- Debugfs producers: residency, PFEAR, LTR, MPHY/PLL, SLP_S0 debug, substate status/live status/residencies/requirements, PSON residency, die C6.
- Telemetry ingestion: `pmc_core_pmt_get_lpm_req()`, `pmc_core_pmt_get_blk_sub_req()`, `pmc_core_get_telem_info()`, `pmc_core_punit_pmt_init()`.
- Init path: `generic_core_init()` chooses SSRAM multi-PMC discovery or legacy single-PMC mapping.
- PM hooks: `pmc_core_suspend()`, `pmc_core_resume()`, `pmc_core_resume_common()`.

Dependencies:
- Central consumer of `struct pmc_reg_map` from platform files.
- Depends on PMT telemetry (`../pmt/telemetry.h`, `ssram_telemetry.h`) and SSRAM helper driver.
- Uses x86 CPU matching, ACPI, DMI, debugfs, sysfs, PCI, and MSR/TSC infrastructure.

Integration role:
- Owns the platform driver `intel_pmc_core`.
- Matches CPU families to `pmc_dev_info` in `intel_pmc_core_ids[]`.
- Bridges declarative platform maps into runtime observability and suspend diagnostics.

Risks:
- `pmc_core_resume_common()` captures `maps` and `offset` from the primary PMC once, then iterates all PMCs; if secondary PMCs need different `lpm_sts` arrays or offsets, the display path may be wrong.
- `pmc_for_each_mode` skips mode `0` because the macro assigns then tests `__cond && ((mode)=...)`; any enabled `S0i2.0`/mode-zero state is silently omitted throughout mode iteration.
- Telemetry failure in SSRAM mode aborts init after MMIO mapping, so PMT endpoint availability is effectively part of platform bring-up for newer platforms.
- `device_initialized` prevents multiple instances globally, which is intentional but makes hotplug/test environments non-reentrant.

Study notes:
- The driver has two data planes: direct PWRM MMIO reads and PMT telemetry reads.
- Most platform files only populate `pmc_reg_map`; understanding `core.c` explains how those tables become user-visible diagnostics.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/core.h`
Purpose: Shared ABI/header for the PMC core driver family. It defines register offsets, device IDs, platform-independent data structures, and helper macros used by all PMC platform sources.

Important symbols/configuration:
- Register/bit constants for SPT, CNP, TGL, ADL, MTL, ARL, LNL, PTL, WCL.
- Core data structures: `pmc_bit_map`, `pmc_reg_map`, `pmc_info`, `pmc`, `pmc_dev`, `pmc_dev_info`.
- PMC indexing: `PMC_IDX_MAIN`, `PMC_IDX_IOE`, `PMC_IDX_PCH`.
- Helper macros: `pmc_for_each_mode` and `DEFINE_PMC_CORE_ATTR_WRITE`.

Dependencies:
- Pulls in ACPI/platform device headers and expects `struct telem_endpoint` from PMT support.
- Exposes externs for cross-file reuse of regmaps and bitmaps.

Integration role:
- Defines the contract between platform data files and `core.c`.
- `pmc_reg_map` is the key extension surface: if a field is populated, `core.c` may create corresponding debugfs/sysfs support.

Risks:
- `pmc_for_each_mode` is subtle and appears to suppress mode value `0`, which affects all LPM mode iteration users.
- `pmc_reg_map` has many optional fields; platform code can compile while leaving semantically required fields unset for some debugfs features.

Study notes:
- The header effectively documents the PMC driver architecture.
- New platform enablement is mostly “fill a `pmc_reg_map`, maybe add a `pmc_dev_info`, maybe add SSRAM `pmc_info` entries.”

## `sources/bpf-next/drivers/platform/x86/intel/pmc/icl.c`
Purpose: Ice Lake platform descriptor built as a small delta over Cannon Lake.

Important symbols/configuration:
- `icl_pfear_map` extends PFEAR decoding with an extra bucket.
- `ext_icl_pfear_map[]` prepends `cnp_pfear_map` and appends Ice Lake-specific entries.
- `icl_reg_map` mostly reuses Cannon Lake offsets/maps but changes `ppfear_buckets`, LTR ignore max, and SLP_S0 step.
- `icl_pmc_dev` only sets `.map`, relying on generic defaults.

Dependencies:
- Entirely depends on shared tables from `cnp.c` and types/constants from `core.h`.

Integration role:
- Selected in `core.c` for Ice Lake and one Tremont alias.
- Demonstrates the incremental inheritance pattern used by later platform files.

Risks:
- Minimal logic means correctness relies on Cannon Lake compatibility assumptions remaining true for all reused fields.

Study notes:
- Good baseline example of a pure data-only platform port with no custom init or suspend behavior.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/lnl.c`
Purpose: Lunar Lake platform description for a newer SSRAM/PMT-based single-SOC PMC topology, plus blocker/substate metadata.

Important symbols/configuration:
- `LNL_LPM_REG_INDEX[]`: telemetry register mapping for substate requirements.
- `lnl_lpm_maps[]` and `lnl_blk_maps[]`: expose both live status maps and “blocker” views; many entries set `blk` to nonzero to mark blocker counters.
- `lnl_socm_reg_map`: enables LPM status, LTR ignore, substate blocker counters, and telemetry GUID `SOCM_LPM_REQ_GUID`.
- `lnl_pmc_info_list[]`: SSRAM device-ID routing for Lunar Lake SOCM.
- `lnl_d3_fixup()`, `lnl_resume()`, `lnl_core_init()`: force unbound NPU/IPU devices into D3 around init/resume.

Dependencies:
- Calls `pmc_core_set_device_d3()`, `generic_core_init()`, `cnl_suspend()`, `cnl_resume()`, `pmc_core_pmt_get_lpm_req()`.
- Consumes many generic register definitions from `core.h`.

Integration role:
- `lnl_pmc_dev` selects SSRAM discovery, PMT requirement reads, and debugfs substate requirement display via `pmc_core_substate_req_regs_fops`.

Risks:
- Many `pmc_bit_map` entries use `blk` metadata as a second meaning beyond simple bit decode; the distinction matters for blocker accounting and is easy to misuse.
- Only one SSRAM `pmc_info` entry is listed, so Lunar Lake assumes a single visible PMC topology.

Study notes:
- Lunar Lake is a transition point where blocker accounting becomes first-class.
- Compare with Panther/Wildcat: they reuse the same blocker-oriented core hooks but switch to block-counter telemetry rather than per-map LPM requirement tables.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/mtl.c`
Purpose: Meteor Lake multi-die platform description. Defines separate regmaps for SOCM, IOEP, and IOEM PMCs plus shared device D3 fixups.

Important symbols/configuration:
- `MTL_LPM_REG_INDEX[]` and PMT GUIDs `SOCP_LPM_REQ_GUID`, `IOEM_LPM_REQ_GUID`, `IOEP_LPM_REQ_GUID`.
- `mtl_socm_reg_map`, `mtl_ioep_reg_map`, `mtl_ioem_reg_map`: three different PMCs with different PFEAR/LPM layouts and MMIO lengths.
- `mtl_pmc_info_list[]`: SSRAM device-ID dispatch table for all supported Meteor Lake PMCs.
- `mtl_pmc_dev`: ties SSRAM, PMT requirement reads, DMU GUIDs, and D3 fixups together.

Dependencies:
- Uses shared `core.h` infrastructure and PMT/D3 helpers from `core.c`.
- Exports several `mtl_socm_*` arrays that later Arrow Lake files reuse.

Integration role:
- One of the first fully multi-PMC platforms handled through SSRAM plus PMT telemetry.
- Serves as a template and symbol provider for Arrow Lake.

Risks:
- Cross-file reuse means MTL bit-layout definitions become part of ARL behavior as well; incorrect reuse has wide blast radius.
- IOEM is declared `static const struct pmc_reg_map`, so only the local `pmc_info` list can reference it, unlike exported MTL SOCM/IOEP maps.

Study notes:
- This file is the main source for shared post-TGL low-power status maps.
- The product matrix comment explains why multiple IOE/PCH die variants exist with shared or near-shared tables.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/pltdrv.c`
Purpose: Fallback platform-device instantiator for older systems lacking ACPI enumeration of `intel_pmc_core`.

Important symbols/configuration:
- `intel_pmc_core_platform_ids[]`: restricted CPU list for forced instantiation; intentionally does not grow for new platforms.
- `pmc_core_platform_init()`: skips if ACPI already exposes `INT33A1`, skips most VMs except Xen dom0, and registers a synthetic `platform_device`.

Dependencies:
- Uses ACPI presence checks, x86 CPU matching, Xen hypervisor helpers, and generic platform-device APIs.

Integration role:
- Provides the `intel_pmc_core` device node required for `core.c` on legacy firmware that omitted the ACPI device.
- Separate from the actual feature support matrix in `core.c`.

Risks:
- Deliberately frozen CPU list means newer platforms must rely on ACPI and will not be force-probed here.
- Manual device creation is global/static and assumes exactly one platform device.

Study notes:
- This is enumeration glue, not PMC logic.
- The comment explicitly documents why no new platforms should be added.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/ptl.c`
Purpose: Panther Lake platform description with blocker-counter telemetry model and SSRAM discovery.

Important symbols/configuration:
- `PCDP_LPM_REQ_GUID`: PMT GUID for blocker requirements.
- `ptl_pcdp_lpm_maps[]` vs `ptl_pcdp_blk_maps[]`: separate views for status bits and blocker counters.
- `ptl_pcdp_reg_map`: adds `num_s0ix_blocker`, `blocker_req_offset`, and selects `pmc_core_pmt_get_blk_sub_req()` rather than normal LPM requirement parsing.
- `ptl_pmc_dev`: uses `pmc_core_substate_blk_req_fops` for debugfs display.

Dependencies:
- Builds on shared constants and reuses some LNL/PTL-exported arrays via `core.h`.
- Calls shared D3 and suspend/resume helpers.

Integration role:
- First visible platform here that uses block-counter telemetry instead of per-map PMT requirement registers.
- Provides a new pattern that Wildcat Lake follows.

Risks:
- `ltr_ignore_max` is set to `LNL_NUM_IP_IGN_ALLOWED`; compatibility is assumed.
- Blocker counter interpretation depends on `blk` fields embedded across many maps; mapping mistakes would distort requirement display rather than hard-fail.

Study notes:
- Compare `sub_req = pmc_core_pmt_get_blk_sub_req` here against `pmc_core_pmt_get_lpm_req` on MTL/LNL/ARL to understand the two telemetry models.
- `Copyright (c) 2025` signals this is newer than most other platform files.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/spt.c`
Purpose: Sunrise Point platform descriptor and compatibility shim for Coffee Lake systems that look like Kaby Lake CPUs but use Cannon Lake-style PCH behavior.

Important symbols/configuration:
- `spt_pll_map`, `spt_mphy_map`, `spt_pfear_map`, `spt_ltr_show_map`, `spt_reg_map`: older platform tables using direct XRAM PFEAR and MPHY/PLL support.
- `spt_pmc_pci_id[]`: PCI probe test for actual Sunrise Point PMC hardware.
- `spt_core_init()`: if SPT PCI ID is absent, falls back to `cnp_pmc_dev` regmap instead of `spt_reg_map`.

Dependencies:
- Uses PCI presence detection plus shared init from `generic_core_init()`.

Integration role:
- Selected for Skylake/Kaby Lake CPUs in `core.c`.
- Encodes the “CPU family does not uniquely determine PMC register model” quirk.

Risks:
- Runtime fallback means the same CPU-ID match can drive different regmaps based on PCI presence; this is correct but non-obvious.
- Older SPT path is the only one here exposing MPHY/PLL status through the XRAM messaging path.

Study notes:
- This is the main legacy branch before CNP/TGL-style LPM support appears.
- The Coffee Lake comment is important when reading CPU-ID dispatch in `core.c`.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/ssram_telemetry.c`
Purpose: Auxiliary PCI driver that discovers PMC SSRAM headers, extracts PMC device IDs and PWRM base addresses, and registers PMT telemetry capability entries through Intel VSEC.

Important symbols/configuration:
- SSRAM header offsets: `SSRAM_PWRM_OFFSET`, `SSRAM_DVSEC_OFFSET`, `SSRAM_PCH_OFFSET`, `SSRAM_IOE_OFFSET`, `SSRAM_DEVID_OFFSET`.
- `pmc_ssram_telemetry_get_pmc()`: reads main or secondary PMC SSRAM headers, stores `devid` and `base_addr`, and registers PMT DVSEC telemetry.
- `pmc_ssram_telemetry_get_pmc_info()`: exported accessor used by `core.c`; returns `-EAGAIN` until probe completion.
- `device_probed` with `smp_wmb()/smp_rmb()`: lockless publication of discovered PMC metadata.

Dependencies:
- Uses PCI BAR access, `intel_vsec_register()`, and the shared `pmc_ssram_telemetry` struct from the local header.
- Consumed directly by `generic_core_init()` via `pmc_core_pmc_add()`.

Integration role:
- Essential for newer SSRAM-backed multi-PMC platforms; it provides both address discovery and PMT capability registration.
- Probe matches on main PMC PCI IDs for MTL/ARL/LNL/PTL/WCL.

Risks:
- Global static state (`pmc_ssram_telems`, `device_probed`) assumes one relevant SSRAM provider system-wide.
- Secondary PMC BAR addresses are trusted if nonzero; no additional validation is done beyond successful mapping.

Study notes:
- This is the discovery half of newer PMC support; `core.c` is the consumer half.
- `pmc_ssram_telemetry_add_pmt()` effectively synthesizes VSEC telemetry entries from SSRAM metadata rather than standard PCI discovery alone.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/ssram_telemetry.h`
Purpose: Small shared header for SSRAM telemetry discovery state.

Important symbols/configuration:
- `struct pmc_ssram_telemetry { u16 devid; u64 base_addr; }`.
- `pmc_ssram_telemetry_get_pmc_info()` declaration.

Dependencies:
- Used by both `ssram_telemetry.c` and `core.c`.

Integration role:
- Defines the narrow ABI between SSRAM discovery and PMC core initialization.

Risks:
- Minimal; all synchronization and lifetime rules live in the `.c` file, not here.

Study notes:
- This header is intentionally tiny because consumers only need device ID plus PWRM base address.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/tgl.c`
Purpose: Tiger Lake platform description and ACPI DSM-based acquisition of low-power mode requirement tables.

Important symbols/configuration:
- `tgl_reg_map` and `tgl_h_reg_map`: LP vs H variants; H adds PSON residency support.
- `pmc_core_get_tgl_lpm_reqs()`: evaluates ACPI DSM UUID `57a6512e-3979-4e9d-9708-ff13b2508972`, function `1`, to fetch LPM requirement buffers.
- `tgl_core_init()`: runs generic init then ACPI DSM requirement fetch.
- Exported `tgl_signal_status_map[]`: reused by later platforms.

Dependencies:
- Reuses Cannon Lake PFEAR/LTR tables.
- Depends on ACPI DSM plumbing instead of PMT telemetry for substate requirements.

Integration role:
- Bridge generation between CNP-style MMIO-only platforms and later PMT-telemetry-driven ones.
- Selected for Tiger Lake, Rocket Lake, Alder Lake-L, and some Raptor Lake aliases in `core.c`.

Risks:
- `devm_kcalloc(&pdev->dev, lpm_size, sizeof(u32), GFP_KERNEL)` appears oversized because `lpm_size` is already byte-sized; memory waste is likely harmless but suggests unit confusion.
- If ACPI DSM returns an unexpected size or is absent, the platform still initializes but loses requirement-display support.

Study notes:
- This is the only visible path here where substate requirements come from ACPI rather than PMT telemetry.
- Comparing `tgl_core_init()` with `mtl_core_init()` shows the platform evolution clearly.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/wcl.c`
Purpose: Wildcat Lake platform description, following the Panther Lake blocker-counter telemetry model with a different PCDN register layout.

Important symbols/configuration:
- `PCDN_LPM_REQ_GUID`: blocker telemetry GUID.
- `wcl_pcdn_reg_map`: enables LPM status, blocker maps, blocker counter count/offset, and shared latch/residency registers.
- Reuses exported PTL arrays `ptl_pcdp_clocksource_status_map`, `ptl_pcdp_vnn_req_status_3_map`, `ptl_pcdp_signal_status_map`.
- `wcl_pmc_dev`: SSRAM-based, uses `pmc_core_pmt_get_blk_sub_req()` and block-requirement debugfs view.

Dependencies:
- Shared core helpers plus PTL-exported maps from `ptl.c`.
- D3 fixup only targets `WCL_NPU_PCI_DEV`.

Integration role:
- Selected in `core.c` for Wildcat Lake CPUs and SSRAM telemetry PCI match table.
- Extends the PTL-style blocker telemetry architecture to a new die layout.

Risks:
- Cross-file reuse from PTL means some signal/clock/VNN layout is assumed identical.
- Some PFEAR and status entries are labeled `RSVD`; user-facing debug output may expose placeholders rather than meaningful IP names.

Study notes:
- Structurally very close to `ptl.c`; main differences are the tables and blocker count.
- If studying blocker telemetry, PTL and WCL should be read together.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/Kconfig`
Purpose: Build-time configuration for Intel Platform Monitoring Technology drivers.

Important symbols/configuration:
- `INTEL_PMT_CLASS`: base class driver.
- `INTEL_PMT_TELEMETRY`: telemetry access driver; depends on `INTEL_VSEC`, selects discovery and class.
- `INTEL_PMT_CRASHLOG`: crashlog driver.
- `INTEL_PMT_DISCOVERY`: discovery driver.
- `INTEL_PMT_KUNIT_TEST`: KUnit suite for discovery/telemetry-related behavior.

Dependencies:
- All PMT features depend on `INTEL_VSEC`; KUnit test also depends on `KUNIT`.

Integration role:
- Controls whether PMC code can use PMT telemetry infrastructure at build time, since PMC files include `../pmt/telemetry.h` and import PMT namespaces.

Risks:
- Help text has a typo: “Platform Monitory Technology” under telemetry.
- `INTEL_PMT_TELEMETRY` selecting `INTEL_PMT_DISCOVERY` means enabling telemetry implicitly pulls discovery infrastructure.

Study notes:
- For PMC SSRAM/PMT-backed platforms, `INTEL_PMT_TELEMETRY` is effectively part of the dependency chain even though that linkage is indirect in these files.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/Makefile`
Purpose: Object build wiring for PMT subdrivers.

Important symbols/configuration:
- `obj-$(CONFIG_INTEL_PMT_CLASS) += pmt_class.o`
- `obj-$(CONFIG_INTEL_PMT_TELEMETRY) += pmt_telemetry.o`
- `obj-$(CONFIG_INTEL_PMT_CRASHLOG) += pmt_crashlog.o`
- `obj-$(CONFIG_INTEL_PMT_DISCOVERY) += pmt_discovery.o`
- `obj-$(CONFIG_INTEL_PMT_KUNIT_TEST) += pmt-discovery-kunit.o`

Dependencies:
- Mirrors the Kconfig symbols one-to-one.

Integration role:
- Encodes the actual binary/module names referenced in Kconfig help and imported namespaces.

Risks:
- None visible; standard Linux `obj-*` composition.

Study notes:
- `pmt_discovery.o` is built from `discovery.o features.o`, so discovery functionality is split even though those source files are not in this subset.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/class.c`
Purpose: Core PMT class driver. It creates `/sys/class/intel_pmt/...` devices, maps PMT regions, exposes common metadata and binary read/mmap access, and handles early-client quirks in address calculation.

Important symbols/configuration:
- `intel_pmt_class`: exported class object with common sysfs groups.
- `intel_pmt_is_early_client_hw()`: checks VSEC quirk flag.
- `pmt_telem_read_mmio()`: generic MMIO telemetry read path with callback override and special aligned-64-bit path for `GUID_SPR_PUNIT`.
- `intel_pmt_dev_create()` / `intel_pmt_dev_destroy()`: generic entry lifecycle.
- `intel_pmt_populate_entry()`: resolves PMT base address for `ACCESS_LOCAL` vs `ACCESS_BARID`.

Dependencies:
- Depends on Intel VSEC auxiliary devices, xarray IDs, sysfs bin attributes, and `telemetry.h` callbacks/types.
- Used by telemetry/crashlog/discovery PMT subdrivers.

Integration role:
- Common substrate all PMT feature drivers build upon.
- Indirect dependency of PMC SSRAM/telemetry support because PMC uses PMT endpoints registered through this stack.

Risks:
- Early-client `ACCESS_LOCAL` handling searches PCI BARs heuristically; if the discovery resource is not within any BAR as expected, entry creation fails.
- `intel_pmt_read()` trusts the decoded region layout and directly forwards MMIO reads.

Study notes:
- This file handles generic PMT region exposure; feature-specific drivers only decode their discovery headers and optionally add extra sysfs.
- The class exposes metadata attributes `guid`, `size`, and `offset`, except for discovery devices where visibility is suppressed.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/class.h`
Purpose: Shared header for PMT class/feature drivers.

Important symbols/configuration:
- PMT access-type helpers: `ACCESS_BARID`, `ACCESS_LOCAL`, `GET_BIR()`, `GET_ADDRESS()`.
- Core structs: `telem_endpoint`, `intel_pmt_header`, `intel_pmt_entry`, `intel_pmt_namespace`.
- Public helpers: `pmt_telem_read_mmio()`, `intel_pmt_dev_create()`, `intel_pmt_dev_destroy()`, `intel_pmt_get_features()`.

Dependencies:
- Pulls in Intel VSEC, xarray, I/O, and the local `telemetry.h`.

Integration role:
- Defines the generic PMT device model shared by telemetry, discovery, and crashlog drivers.

Risks:
- `intel_pmt_entry` is multi-purpose and fairly stateful; feature drivers must populate fields in the expected order around `intel_pmt_dev_create()`.

Study notes:
- `intel_pmt_namespace` is the abstraction that lets each PMT feature plug into the generic class/device creation logic.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/crashlog.c`
Purpose: PMT crashlog feature driver. It discovers crashlog-capable PMT entries, decodes supported crashlog versions, and exposes control/status sysfs knobs.

Important symbols/configuration:
- Header decode constants for crashlog type/version and register layout.
- `struct crashlog_info` describes per-version status/control bit assignments and sysfs group.
- Supported variants: type 1 version 0 and version 2 only.
- Sysfs attributes: `enable`, `trigger`; plus `clear`, `consumed`, `error`, `rearm` for version 2.
- Driver entry points: `pmt_crashlog_probe()` / `pmt_crashlog_remove()` on auxiliary device `intel_vsec.crashlog`.

Dependencies:
- Uses generic PMT class helpers from `class.c`.
- Depends on auxiliary bus instances created by Intel VSEC.

Integration role:
- One PMT feature consumer alongside telemetry/discovery.
- Demonstrates how PMT feature drivers layer custom control logic atop `intel_pmt_entry`.

Risks:
- Unsupported crashlog types/versions return `1` from header decode, which is treated by probe as “skip this resource”; behavior is intentional but easy to miss.
- Control paths rely on bit-level semantics from the discovery header version; a bad decode would expose wrong sysfs actions.

Study notes:
- Version 0 combines status/control in one register; version 2 splits them and adds richer state machine bits.
- Mutex coverage is focused on control register updates, not general reads.

## `sources/bpf-next/drivers/platform/x86/intel/pmt/discovery-kunit.c`
Purpose: KUnit smoke/integration test for PMT discovery API `intel_pmt_get_regions_by_feature()`.

Important symbols/configuration:
- `PMT_FEATURE_COUNT` derived from `FEATURE_MAX + 1`.
- `test_intel_pmt_get_regions_by_feature()`: iterates all valid feature IDs, fetches region groups, logs details, validates nonzero GUIDs and non-null mapped addresses, and releases groups via `intel_pmt_put_feature_group()`.

Dependencies:
- Uses exported PMT discovery feature API and feature-name tables from `<linux/intel_pmt_features.h>`.
- Requires `CONFIG_INTEL_PMT_KUNIT_TEST`.

Integration role:
- Regression coverage for discovery metadata enumeration, not for PMC directly.
- Useful for validating PMT region plumbing that PMC telemetry ultimately relies on.

Risks:
- Assertions like `KUNIT_ASSERT_GE(..., 0)` on unsigned fields are tautological and do not add real coverage.
- This is environment-dependent: absence of PMT features only warns, so the suite is more diagnostic than strict.

Study notes:
- The test is best read as an enumeration/visibility probe rather than deep semantic validation.
- It exercises release discipline with `intel_pmt_put_feature_group()`, which matters for PMT discovery API consumers.
