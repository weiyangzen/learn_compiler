# Research: sources/bpf-next/arch/arm/mach-omap2/cminst44xx.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomain.c`
Core OMAP clockdomain manager: owns the global `clkdm_list`, resolves name-based dependencies, registers SoC-specific `clkdm_ops`, and exposes the lifecycle used by clocks/hwmods (`clkdm_clk_enable/disable`, `clkdm_allow_idle/deny_idle`, dependency add/remove, context save/restore). It depends on powerdomain services (`pwrdm_lookup`, `pwrdm_lock`, `pwrdm_state_switch_nolock`), SoC detection, CPU PM notifier hooks, and arch callbacks in `arch_clkdm`. Risks: dependency usecounts are decremented without underflow guards in `_clkdm_del_*`, `clkdm_add_sleepdep()` / `clkdm_del_sleepdep()` look up `wkdep_srcs` instead of `sleepdep_srcs`, and AM43xx notifier-driven context save/restore only works if the registered ops actually implement those hooks.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomain.h`
Public contract for the clockdomain layer: defines capability flags, `struct clockdomain`, dependency descriptors, autodeps, and the `struct clkdm_ops` ABI that SoC backends must fill. Important fields are `pwrdm`, `dep_bit`, `prcm_partition/cm_inst/clkdm_offs`, `wkdep_srcs`, `sleepdep_srcs`, `usecount`, and `forcewake_count`; these encode both topology and register addressing. Study note: the framework mixes name-based static data with runtime pointer resolution through unions, so most SoC data files intentionally initialize only `.name` members and rely on later fixup.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains2420_data.c`
Static OMAP2420 clockdomain inventory plus wakeup-dependency tables; it binds names like `mpu_clkdm`, `core_l3_clkdm`, and `gfx_clkdm` to powerdomains and `clktrctrl_mask` values from `cm-regbits-24xx.h`. Integration is minimal and init-time only: `omap242x_clockdomains_init()` checks `cpu_is_omap242x()`, registers `omap2_clkdm_operations`, loads the table, then runs common clockdomain initialization. Risks/study notes: 24xx has no programmable sleep dependencies, several dependency semantics are documented as TODO, and correctness depends on matching `dep_bit`/register masks with external PRCM headers.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains2430_data.c`
Equivalent static inventory for OMAP2430, adding `mdm_clkdm` and 2430-specific wakeup topology (`core_2430_wkdeps`, `mpu_2430_wkdeps`, `mdm_2430_wkdeps`). It still uses `omap2_clkdm_operations` and the same init sequence as 2420, but with different `dep_bit` and `AUTOSTATE` selections. Study note: comments explicitly call out shared dep bits for `core_l3`/`core_l4` as a potential usecounting problem, so the data layout already documents a hardware-model limitation.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains2xxx_3xxx_data.c`
Common OMAP2/3 dependency data: exports `gfx_24xx_wkdeps`, `dsp_24xx_wkdeps`, and the shared implicit `wkup_common_clkdm`. This file is pure topology/configuration, consumed by both 24xx and 3xxx SoC tables and by the common clockdomain registration APIs. Risk/study note: `wkup_common_clkdm` is intentionally “implicit” and minimal, so other code must tolerate a clockdomain with no `clktrctrl_mask` or software-idle controls.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains33xx_data.c`
AM33xx clockdomain definitions built around `cm_inst` + `clkdm_offs` addressing rather than older `clktrctrl_mask`/`dep_bit` style. Each static `struct clockdomain` maps directly onto CM clockstate-control offsets from `cm33xx.h`; `am33xx_clockdomains_init()` registers `am33xx_clkdm_operations` and the table. Study note: almost every domain is `CLKDM_CAN_SWSUP`, which fits the AM33xx backend’s force-sleep/wakeup centric implementation.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains3xxx_data.c`
Large OMAP3 family topology file covering 3430 ES1/ES2, AM35x variants, wakeup and sleep dependencies, plus deprecated autodep policy arrays. Integration hinges on `omap_rev()`: common domains are always registered, then revision-specific tables and either `clkdm_autodeps` or `clkdm_am35x_autodeps` are loaded before `clkdm_complete_init()`. Risks: many comments document incomplete hardware-dependency modeling, special handling for `CLKDM_MISSING_IDLE_REPORTING`, and autodeps are energy-costly compatibility machinery rather than a preferred design.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains43xx_data.c`
AM43xx clockdomain inventory using OMAP4-style partition/instance/offset addressing (`prcm_partition`, `cm_inst`, `clkdm_offs`) with `am43xx_clkdm_operations`. It is mostly static data plus a thin init wrapper calling `clkdm_register_platform_funcs`, `clkdm_register_clkdms`, and `clkdm_complete_init`. Risk: some domains have no `.flags`, and this matters because the common framework gates force-sleep/wakeup and idle-mode operations strictly on those bits.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains44xx_data.c`
Auto-generated OMAP4 clockdomain map with static wakeup/sleep dependency arrays and fully populated `struct clockdomain` register coordinates. Important symbols are the many `*_wkup_sleep_deps` arrays and `dep_bit` assignments that feed the OMAP4 backend’s `STATICDEP` programming. Study note: this file is hardware-database derived and should be treated as generated configuration, not hand-maintained logic; consistency with `cm1_44xx.h`, `cm2_44xx.h`, and `cm-regbits-44xx.h` is the main invariant.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains54xx_data.c`
Auto-generated OMAP54xx equivalent of the OMAP4 data file, with newer domain names (`l3main1`, `wkupaon`, `gpu`, `ipu`, etc.) and OMAP54xx-specific `STATDEP` bit positions. It integrates via `omap54xx_clockdomains_init()` using `omap4_clkdm_operations`, so the behavior is still the shared OMAP4+ backend. Study note: dependency arrays are dense and often symmetric between wakeup and sleep, reflecting the OMAP4+ backend’s shared `STATICDEP` implementation for both operations.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains7xx_data.c`
Auto-generated DRA7xx clockdomain description, broader than OMAP54xx and featuring duplicated accelerator families (`eve*`, `dsp*`, `ipu*`, `pcie`, `gmac`, `vpe`). It uses the same OMAP4-style backend and encodes dependencies through `dep_bit` and `*_wkup_sleep_deps` arrays. Risk/study note: the file is very topology-heavy; correctness depends more on the generated register coordinates and dependency coverage than on any local control logic.

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains81xx_data.c`
TI81xx clockdomain tables for TI814x/TI816x, using the AM33xx backend and simple `cm_inst`/`clkdm_offs` mapping. The unusual part is structural: despite the `.c` suffix, the file is wrapped in a header guard, so it behaves like a guarded translation unit and documents 814x/816x capability differences in comments. Risk: `TI81XX_CM_ETHERNET_CLKDM` and `TI81XX_CM_ALWON_L3_MED_CLKDM` share the same offset, and the backend/flags comments already suggest partial hardware uncertainty.

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-24xx.h`
24xx CM bit definitions: `AUTOSTATE_*` masks, idle-status shifts, PLL autoidle fields, and clocksource selectors used by both data tables and low-level CM code. It has no logic, but its masks are ABI-like constants for register programming in `cm2xxx.c` and the OMAP2 clockdomain backend. Study note: several masks are single-bit mode selectors, so callers rely on `__ffs(mask)` patterns rather than fixed literal shifts.

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-33xx.h`
AM33xx CM register-field catalog covering `CLKTRCTRL`, `IDLEST`, `MODULEMODE`, various divider fields, and optional clock gates. This header feeds `cm33xx.c` and AM33xx/TI81xx data tables, especially for clockdomain state transitions and module enable/disable logic. Study note: it is broad and not clockdomain-specific; only a small subset (`AM33XX_CLKTRCTRL_MASK`, `AM33XX_IDLEST_MASK`, `AM33XX_MODULEMODE_MASK`) is central to the subset here.

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-34xx.h`
OMAP3430 CM bit definitions, especially the `CLKTRCTRL_*` masks and the OMAP3 clockstate mode constants `OMAP34XX_CLKSTCTRL_DISABLE_AUTO/FORCE_SLEEP/FORCE_WAKEUP/ENABLE_AUTO`. It underpins both OMAP3 clockdomain control and AM33xx/OMAP4 code paths that reuse those mode encodings. Risk/study note: many field names are revision-specific (`ES1`, `ES2`) and encode register-layout quirks directly into symbol names.

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-44xx.h`
Auto-generated OMAP44xx bit positions for `STATDEP`, `CLKTRCTRL`, `IDLEST`, and `MODULEMODE`. It is consumed by OMAP4 data tables and `cminst44xx.c` to interpret and program `CM_CLKSTCTRL`, `CM_STATICDEP`, and module clock-control state. Study note: the header is intentionally narrow; most OMAP4 register addressing lives in `cm1_44xx.h` / `cm2_44xx.h`, while this file provides only bitfield coordinates.

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-54xx.h`
Auto-generated OMAP54xx register-bit catalog, mixing `STATDEP` shifts with many DPLL/clock-select/optional-clock gate fields. Within this subset, the `STATDEP` symbols are the critical link between clockdomain data and `STATICDEP` programming. Study note: it is a generated superset; most symbols are not referenced by the clockdomain path shown here.

## `sources/bpf-next/arch/arm/mach-omap2/cm-regbits-7xx.h`
Auto-generated DRA7xx `STATDEP` shift definitions used by the DRA7xx clockdomain data file. It is purely declarative and exists so `dep_bit` fields in `clockdomains7xx_data.c` can be meaningful to the OMAP4-style backend. Risk is mostly maintenance: generated data and generated bit positions must stay in sync.

## `sources/bpf-next/arch/arm/mach-omap2/cm.h`
Common CM interface contract: defines timeouts, the per-SoC `struct cm_ll_data` callback table, global CM base descriptors, and the exported wrappers (`omap_cm_wait_module_ready`, `omap_cm_module_enable`, `omap_cm_xlate_clkctrl`, etc.). It bridges SoC-specific CM backends and higher layers that want uniform module-control semantics. Study note: the split between register-address translation and module state polling is deliberate, letting common code hide major PRCM layout differences.

## `sources/bpf-next/arch/arm/mach-omap2/cm1_44xx.h`
OMAP44xx CM1 base/instance/register-offset macros for the CM1 partition. It provides concrete base address `OMAP4430_CM1_BASE`, instance offsets, and clockdomain register offsets used by OMAP4 data and CM backend code. Study note: despite the “44xx” name, comments admit naming inconsistency across OMAP4/OMAP44XX/OMAP4430.

## `sources/bpf-next/arch/arm/mach-omap2/cm1_54xx.h`
OMAP54xx CM1-equivalent address map for the `CM_CORE_AON` partition, including base address, instance offsets, and per-clockdomain offset macros. It is consumed by `clockdomains54xx_data.c` and the OMAP4+ backend. Study note: all `*_CDOFFS` are relative to instance base, matching the `prcm_partition/cm_inst/clkdm_offs` tuple used throughout OMAP4+.

## `sources/bpf-next/arch/arm/mach-omap2/cm1_7xx.h`
DRA7xx CM1/`CM_CORE_AON` addressing macros, including the richer accelerator instance list (`DSP1/2`, `EVE1-4`, `IPU`, `RTC`, `VPE`). These constants are the source of truth for DRA7xx AON clockdomain register placement. Study note: `IPU` exposes both `IPU1_CDOFFS` and `IPU_CDOFFS`, which mirrors the separate `ipu1_clkdm` and `ipu_clkdm` objects in the data table.

## `sources/bpf-next/arch/arm/mach-omap2/cm2_44xx.h`
OMAP44xx CM2 base, instance, and clockdomain register offsets for the non-CM1 partition. It is heavily referenced by the OMAP4 data file to fill `cm_inst`/`clkdm_offs` and by backend code that computes absolute register addresses. Study note: offsets like `L4SEC_CDOFFS` are not contiguous with the main `L4PER` block, so callers must treat them as exact hardware constants.

## `sources/bpf-next/arch/arm/mach-omap2/cm2_54xx.h`
OMAP54xx `CM_CORE` address map, analogous to `cm2_44xx.h` but with OMAP54xx domain names and offsets. It supplies all non-AON instance bases and per-domain `CDOFFS` used by the generated OMAP54xx clockdomain table. Study note: domain names and offset grouping (`L3MAIN*`, `MIPIEXT`, `L4PER`, `L4SEC`) closely mirror the topology in `clockdomains54xx_data.c`.

## `sources/bpf-next/arch/arm/mach-omap2/cm2_7xx.h`
DRA7xx `CM_CORE` base/instance/register-offset macros for non-AON domains such as `L3INIT`, `GPU`, `L4PER`, and `ATL`. It is the addressing layer behind `clockdomains7xx_data.c`. Risk/study note: some offsets are sparse or non-round (`0x01fc`, `0x0520`), reinforcing that these values come from hardware layout rather than software-friendly grouping.

## `sources/bpf-next/arch/arm/mach-omap2/cm2xxx.c`
OMAP2 CM backend implementation: provides DPLL autoidle helpers, module-ready polling, clockdomain hwsup toggles via `CM_CLKSTCTRL`, and the `omap2_clkdm_operations` vtable. It depends on raw OMAP2 CM accessors from `cm2xxx_3xxx.h`, PRM definitions, and the generic `cm_register()` interface. Risks: `omap2xxx_cm_set_dpll_disable_autoidle()` and `omap2xxx_cm_set_dpll_auto_low_power_stop()` appear semantically reversed relative to the values they write, and the backend only covers wake dependencies plus force sleep/wakeup, reflecting OMAP2 hardware limits.

## `sources/bpf-next/arch/arm/mach-omap2/cm2xxx.h`
OMAP2-specific CM register macros layered on top of the shared OMAP2/3 definitions, plus prototypes for the OMAP2 backend helpers. It defines extra register offsets like `OMAP24XX_CM_FCLKEN2` and exports routines for DPLL autoidle, retention checks, and divider programming. Study note: this header is the SoC-specific extension point for older CM layouts, while most raw access primitives live in `cm2xxx_3xxx.h`.

## `sources/bpf-next/arch/arm/mach-omap2/cm2xxx_3xxx.h`
Shared OMAP2/3 CM register offsets and inline MMIO helpers (`omap2_cm_read_mod_reg`, `omap2_cm_write_mod_reg`, RMW helpers, bitfield extractors). This is the foundational low-level dependency for both `cm2xxx.c` and `cm3xxx.c`, and indirectly for clockdomain backends that manipulate module registers. Study note: these helpers assume `cm_base` has already been initialized by `cm_common.c`; there is no local guard against an unset mapping.

## `sources/bpf-next/arch/arm/mach-omap2/cm33xx.c`
AM33xx/TI81xx CM backend implementing module-enable/disable, module-ready/idle polling, clockdomain force sleep/wakeup, hwsup mode toggling, and clockdomain context save/restore. Important symbols are `_clkctrl_idlest`, `_clktrctrl_write`, `am33xx_cm_wait_module_ready/idle`, `am33xx_clkdm_*`, and the registered `am33xx_cm_ll_data` / `am33xx_clkdm_operations`. Risks/study notes: it reuses OMAP34xx clockstate-mode constants, contains a suspend-specific `CLKDM_STANDBY_FORCE_WAKEUP` quirk for `l4ls`, and only saves the `CLKTRCTRL` state rather than broader module context.

## `sources/bpf-next/arch/arm/mach-omap2/cm33xx.h`
AM33xx CM base/instance/offset macros and a few absolute register-address helpers for common CM registers. It is the address dictionary used by AM33xx data tables and the AM33xx backend. Study note: unlike the OMAP4+ partitioned scheme, AM33xx exposes a single `cm_base`, so `cm_inst` is enough to locate a clockdomain register.

## `sources/bpf-next/arch/arm/mach-omap2/cm3xxx.c`
OMAP3 CM backend: adds sleep dependency programming (`CM_SLEEPDEP`), force sleep/wakeup/hwsup control, autodep orchestration during clock enable/disable, IDLEST splitting, and extensive OMAP3 CM context save/restore. It registers `omap3_clkdm_operations` and a smaller `cm_ll_data` that mainly provides address-splitting and ready polling, while raw clockdomain logic still reaches directly into CM registers. Risks: autodeps are deprecated but still essential here, `CLKDM_MISSING_IDLE_REPORTING` drives non-obvious special cases, and the large handcrafted save/restore block is maintenance-heavy and revision-sensitive.

## `sources/bpf-next/arch/arm/mach-omap2/cm3xxx.h`
OMAP3-specific CM register definitions and prototypes for the OMAP3 backend/context routines. It extends the shared OMAP2/3 CM header with OMAP3-only offsets like `OMAP3430_CM_SLEEPDEP`, `OMAP3430_CM_CLKEN_PLL`, and `OMAP3_CM_CLKOUT_CTRL_OFFSET`. Study note: some symbolic aliases reuse generic register slots for different meanings (`CM_CLKSEL2` as `CM_SLEEPDEP`), which explains why backend code is tightly SoC-specific.

## `sources/bpf-next/arch/arm/mach-omap2/cm44xx.h`
Tiny common OMAP4+ CM header defining shared offsets `OMAP4_CM_CLKSTCTRL` and `OMAP4_CM_STATICDEP`, plus the `omap4_cm_init()` prototype. It exists so both data files and `cminst44xx.c` can agree on per-clockdomain register layout across OMAP4/5/DRA7/AM43xx-style backends. Study note: most of the real register map lives in the `cm1_*` / `cm2_*` headers; this file is just the common per-domain structure.

## `sources/bpf-next/arch/arm/mach-omap2/cm81xx.h`
TI81xx CM module and clockdomain offset macros used by the TI81xx clockdomain table. It contains only constants: module base offsets and the per-domain offsets for ALWON, ACTIVE, IVAHD, SGX, and DEFAULT blocks. Risk/study note: some symbolic names overlap the same numeric offsets, so correctness depends on pairing them with the right CM instance.

## `sources/bpf-next/arch/arm/mach-omap2/cm_common.c`
Common CM registration and DT-driven initialization layer: stores the active `cm_ll_data`, exposes uniform wrappers, maps `cm_base`/`cm2_base`, and ties compatible strings to backend init records in `omap_cm_dt_match_table`. Integration role is central: every SoC backend registers here, and later clock/provider code calls these wrappers instead of SoC-specific functions directly. Risks/study notes: `cm_register()` is single-owner, so init ordering matters; `omap2_cm_base_init()` conditionally invokes backend init based on mapping availability, and any mismatch between DT compatibles and expected instance layout will break all later MMIO helpers.

## `sources/bpf-next/arch/arm/mach-omap2/common-board-devices.h`
Minimal board-level declaration header exposing `n8x0_legacy_init()` and `n8x0_menelaus_platform_data`. It sits outside the clockdomain/CM core and only provides linkage for legacy board-device setup. Study note: no local logic or configuration beyond the external symbols.

## `sources/bpf-next/arch/arm/mach-omap2/common.c`
Small common-machine helper file: provides a weak OMAP2 fallback for `omap_secure_ram_reserve_memblock()` and the shared `omap_reserve()` hook that reserves secure RAM and interconnect barrier memory. Integration is early boot and memory-reservation oriented, not clock-management related. Study note: the weak stub is intentional so common code links even when secure RAM support is absent.

## `sources/bpf-next/arch/arm/mach-omap2/common.h`
Large common OMAP2+ platform header collecting PM init hooks, restart hooks, low-level CPU/cache helpers, DT/platform glue, and the `omap_test_timeout` busy-wait macro used by CM backends. Within this subset its main dependency role is exposing `omap_test_timeout`, global init prototypes, and conditional stubs that let architecture-specific code compile across many configs. Risk/study note: `omap_test_timeout` is a polling macro with `udelay(1)`, so all CM ready/idle waits here are synchronous microsecond spins rather than sleepable waits.
