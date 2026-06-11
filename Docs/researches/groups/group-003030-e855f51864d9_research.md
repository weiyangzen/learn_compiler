## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs8300.c`
- Purpose: Qualcomm QCS8300 TLMM pinctrl driver. It is mostly static SoC description data for `pinctrl-msm`, plus a minimal OF platform-driver wrapper for `qcom,qcs8300-tlmm`.
- Important symbols/configuration:
  - `PINGROUP`, `SDC_QDSD_PINGROUP`, `UFS_RESET` stamp out `struct msm_pingroup` entries with register layout and bit positions.
  - `qcs8300_pins` defines GPIOs `0..132` plus dedicated `UFS_RESET` and `SDC1_*` pins.
  - `enum qcs8300_functions`, `*_groups[]`, and `qcs8300_functions[]` encode mux function namespace and function-to-group membership.
  - `qcs8300_groups[]` is the main per-pin mux table; `qcs8300_pdc_map[]` maps GPIOs to wake IRQ lines.
  - `qcs8300_pinctrl.egpio_func = 11` means the 12th function slot in `PINGROUP` is treated as eGPIO mode.
- Dependencies: relies on `pinctrl-msm.h` macros/types and `msm_pinctrl_probe()`. Uses DT match only; no ACPI path here.
- Integration role: this file contributes the ABI-like SoC pin database that consumers reference from DT pinctrl states. The platform driver just hands the tables to the common Qualcomm pinctrl core.
- Risks:
  - Large hand-maintained tables are easy to desynchronize; `ngpios = 134` is notable because visible normal GPIO descriptors run `0..132`, so the off-by-one semantics must match common-core expectations.
  - Several group lists visibly repeat pins (`qup0_se7_groups`, `qup1_se3_groups`, `qup1_se7_groups`, `tb_trig_groups`-style duplicates elsewhere in this family). That may be intentional positional encoding, but it is fragile.
  - `QUP_I3C` and related offsets are defined but unused in the shown file, suggesting either pending support or leftover scaffolding.
- Study notes: compare this against other recent Qualcomm TLMM drivers to understand recurring register fields (`mux_bit`, `pull_bit`, interrupt bits) and SoC-specific deviations such as `intr_target_kpss_val = 3` and eGPIO handling.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qdf2xxx.c`
- Purpose: ACPI-oriented Qualcomm QDF2xxx GPIO-only pinctrl driver. The header comment is the key design note: firmware configures pinmux, so Linux only exposes approved GPIOs via the shared MSM TLMM core.
- Important symbols/configuration:
  - `MAX_GPIOS = 256` and `NAME_SIZE = 8` bound dynamic allocation and GPIO-name generation.
  - `qdf2xxx_pinctrl_probe()` reads ACPI/device properties `num-gpios` and `gpios`, allocates `pins`, `groups`, and per-GPIO names, then fills only approved GPIO entries with TLMM register offsets.
  - Unsupported GPIO indices still get `pins[i].number` and `groups[i].grp.pins` so indices stay aligned.
  - Uses `intr_target_kpss_val = 1`, unlike many DT Qualcomm TLMM drivers that use `3` or `4`.
- Dependencies: `device_property_*` APIs, ACPI match table `QCOM8002`, and the common `msm_pinctrl_probe()` path.
- Integration role: bridges ACPI firmware properties into a synthetic `msm_pinctrl_soc_data` at probe time, avoiding a static SoC table and avoiding duplicate GPIO logic outside `pinctrl-msm`.
- Risks:
  - The driver trusts the `gpios` property contents; it bounds count but does not visibly reject duplicate GPIO numbers or out-of-range entries before indexing `groups[gpio]`/`pins[gpio]`.
  - Because only approved GPIOs get names and register metadata, downstream behavior depends heavily on firmware accuracy.
  - No mux/function tables are populated, by design; callers expecting full pinctrl features would not get them.
- Study notes: this is the outlier in the set. It shows the minimum fields `msm_pinctrl_probe()` needs for GPIO exposure and is useful for understanding what parts of the MSM pinctrl core are optional.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qdu1000.c`
- Purpose: Static DT-based TLMM description for QDU1000. Like other Qualcomm pinctrl files, it mostly declares pin/function/group/register metadata and registers a simple platform driver for `qcom,qdu1000-tlmm`.
- Important symbols/configuration:
  - `REG_BASE = 0x100000` and `REG_SIZE = 0x1000` shift per-GPIO control blocks into a nonzero MMIO region.
  - `qdu1000_pins` exposes GPIOs `0..150` plus `SDC1_*` dedicated pins; `ngpios = 151` matches GPIO count excluding the SD controller pins.
  - `enum qdu1000_functions` covers QUP, qlink, qspi, DDR PXI/BIST, Ethernet interrupt lines, timing signals, USB, and audio-related muxes.
  - `qdu1000_groups[]` contains many intentionally empty/dummy GPIO slots to preserve pin index alignment.
  - `QUP_I3C` and `UFS_RESET` macros are present, but only the SDC macro is used in the visible snippet.
- Dependencies: `pinctrl-msm.h` shared macros/core and OF platform registration.
- Integration role: central pin database for QDU1000 board DTs; pinctrl state nodes ultimately select functions from these group tables.
- Risks:
  - Manual arrays are extensive and repetitive; mismatches between `*_groups[]`, `qdu1000_functions[]`, and `qdu1000_groups[]` are easy to introduce.
  - The defined `UFS_RESET` macro appears unused while no `UFS_RESET` pin is present in `qdu1000_pins`, so this file differs from nearby Qualcomm templates and may confuse maintenance.
  - Many GPIOs are left as blank groups; accidental DT references to nonexistent functionality will fail only at integration time.
- Study notes: QDU1000 is a good example of a large but still conventional MSM TLMM table, with heavy reuse of the same register bit layout and a broad mux namespace spanning networking, DDR test, and QUP blocks.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sa8775p.c`
- Purpose: Qualcomm SA8775P TLMM driver with DT matching, wakeirq mapping, and explicit eGPIO support.
- Important symbols/configuration:
  - `PINGROUP` includes `egpio_enable`, `egpio_present`, and `intr_target_width = 4`, which is a notable register-layout difference from simpler Qualcomm variants.
  - `qcs`-style helper macros also define dedicated `UFS_RESET` and `SDC1_*` pins.
  - `sa8775p_pins` covers GPIOs `0..148`, then `UFS_RESET` and SDC pins; `ngpios = 150`.
  - `sa8775p_pinctrl.egpio_func = 9` means eGPIO is encoded in the last mux slot for groups that expose it.
  - `sa8775p_pdc_map[]` wires a large subset of GPIOs to wake IRQs.
- Dependencies: shared `pinctrl-msm` core, DT match `qcom,sa8775p-tlmm`.
- Integration role: provides the authoritative mux map for SA8775P DT pinctrl states, including special-purpose display, Ethernet, QUP, audio, and eGPIO wiring.
- Risks:
  - Hand-authored tables contain visible duplicates that may be positional rather than semantic, e.g. `qup1_se6_groups[] = { "gpio56", "gpio56", "gpio57", "gpio57" }` and `tb_trig_groups[] = { "gpio17", "gpio17" }`; these deserve careful review when changing function macros.
  - The file defines `QUP_I3C` offsets but does not use them in the shown code.
  - eGPIO support depends on the function-slot numbering staying in sync with `egpio_func = 9`; edits to `PINGROUP` ordering would be high risk.
- Study notes: compared with `qdu1000.c`, this file shows a newer Qualcomm TLMM variant with richer interrupt target encoding and explicit eGPIO plumbing.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sar2130p.c`
- Purpose: Qualcomm SAR2130P TLMM driver with DT registration and wakeirq mapping.
- Important symbols/configuration:
  - `PINGROUP` uses `intr_target_kpss_val = 4`, a notable SoC-specific choice versus the `3` seen in many peers.
  - `sar2130p_pins` defines GPIOs `0..155` plus `SDC1_*`; `ngpios = 156`.
  - The mux namespace is unusually granular: many separate `phase_flagN` and `qdss_gpioN` enumerants are used instead of a single shared function name.
  - `sar2130p_groups[]` mixes ordinary TLMM pins with many dummy groups and dedicated SDC entries.
  - `sar2130p_pdc_map[]` is large and important for suspend/wakeup behavior.
- Dependencies: `pinctrl-msm` shared driver and OF match `qcom,sar2130p-tlmm`.
- Integration role: feeds the common MSM pinctrl core with a dense SAR2130P-specific mux table used by DT consumers.
- Risks:
  - The split `phase_flag0..31` / `qdss_gpio0..15` namespace increases maintenance burden because group/function synchronization is harder than with shared function names.
  - Some group lists visibly repeat entries (`qdss_cti_groups` contains duplicated `"gpio38"` and `"gpio53"`), and `tsense_pwm1_groups`/`tsense_pwm2_groups` both map to `"gpio86"`.
  - The OF match entry includes `.data = &sar2130p_tlmm`, but the probe ignores match data and passes the same global table directly; harmless, but redundant.
- Study notes: this file is useful for understanding a pinctrl model where logical functions are exploded into many one-off mux IDs rather than one function shared across many groups.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7180.c`
- Purpose: Qualcomm SC7180 TLMM driver with tile-aware register topology, OF probing, runtime PM hooks, and wakeirq errata annotation.
- Important symbols/configuration:
  - `sc7180_tiles[]` and the `enum { NORTH, SOUTH, WEST }` define tile names; each `PINGROUP` stores a `.tile`.
  - `PINGROUP` includes the tile parameter, unlike the simpler monolithic TLMM files.
  - `sc7180_pins` exposes GPIOs `0..118`, `UFS_RESET`, `SDC1_*`, and `SDC2_*`; `ngpios = 120`.
  - `sc7180_pinctrl.tiles`, `.ntiles`, and `.wakeirq_dual_edge_errata = true` are the standout SoC-level configuration knobs.
  - Driver `.pm = &msm_pinctrl_dev_pm_ops` explicitly wires common power-management ops.
- Dependencies: `pinctrl-msm.h` common core, OF match `qcom,sc7180-pinctrl`, PM ops from the common layer.
- Integration role: encodes SC7180’s partitioned TLMM register space and special wake IRQ behavior so the common driver can route operations per tile and apply errata handling.
- Risks:
  - Tile assignment is a critical correctness field; a wrong `NORTH/SOUTH/WEST` value would point register accesses at the wrong MMIO bank.
  - The function namespace includes unusual names such as `_V_GPIO`, `_V_PPS_IN`, `_V_PPS_OUT` and mixed-case `PLL_BIST`, which are easy to mishandle in refactors.
  - `qdss_groups` is a large positional list alternating many GPIOs; its structure is not self-validating.
- Study notes: this is the best example in the set for studying non-uniform TLMM layout and how the MSM pinctrl core supports per-tile addressing plus wakeirq errata flags.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7280-lpass-lpi.c`
- Purpose: LPASS LPI pinctrl variant for SC7280/SM8350 audio-subsystem GPIOs, using the separate `pinctrl-lpass-lpi` framework rather than `pinctrl-msm`.
- Important symbols/configuration:
  - `enum lpass_lpi_functions` enumerates LPI mux functions for SoundWire, DMIC, I2S, quad MI2S, and GPIO.
  - `sc7280_lpi_pins` defines only 15 pins (`gpio0..gpio14`), showing this is a small audio-local pin controller.
  - `sc7280_groups[]` uses `LPI_PINGROUP(pin, slew, f1, f2, ...)`; several pins use `LPI_NO_SLEW` while others provide explicit slew indices.
  - `sc7280_functions[]` and `sc7280_lpi_data` form the variant descriptor consumed by generic `lpi_pinctrl_probe`.
  - One driver supports both `qcom,sc7280-lpass-lpi-pinctrl` and `qcom,sm8350-lpass-lpi-pinctrl`.
- Dependencies: `pinctrl-lpass-lpi.h` helpers/types and generic `lpi_pinctrl_probe` / `lpi_pinctrl_remove`.
- Integration role: supplies per-SoC LPASS pin topology to a reusable LPI pinctrl implementation, separate from the main TLMM domain.
- Risks:
  - Function selection is very positional; a change in `LPI_MUX_*` enum ordering would silently corrupt mux programming.
  - Shared data for both SC7280 and SM8350 assumes identical LPASS LPI wiring in this subset.
  - The file has no wakeirq or GPIO-bank metadata, so all behavior is delegated to the LPI framework.
- Study notes: this is structurally different from the TLMM files and is the cleanest example here of a small variant table feeding a reusable pinctrl backend.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sc7280.c`
- Purpose: Qualcomm SC7280 main TLMM driver with a very large static mux database, eGPIO support, wakeirq mapping, and DT probe wrapper.
- Important symbols/configuration:
  - `sc7280_pins` defines GPIOs `0..174`, then `UFS_RESET`, `SDC1_*`, and `SDC2_*`; `ngpios = 176`.
  - `PINGROUP` includes eGPIO bits, and `sc7280_pinctrl.egpio_func = 9` marks the last mux slot as eGPIO mode.
  - The mux namespace is broad: camera, QUP, display, MI2S, MSS GRFC, qlink, UIM, USB PHY, test/trace, and SDC4 alternate pins.
  - `sc7280_groups[]` contains many ordinary muxed GPIOs plus a large eGPIO-only tail (`gpio144..174`) where some pins also expose QDSS/CTI.
  - `sc7280_pdc_map[]` provides suspend wake routing for many GPIOs.
- Dependencies: `pinctrl-msm.h`, OF match `qcom,sc7280-pinctrl`, and common PM ops via `msm_pinctrl_dev_pm_ops`.
- Integration role: primary pinctrl description for SC7280 systems; DT pinctrl states and wakeup behavior depend on these tables being internally consistent.
- Risks:
  - High table density and many overlapping functions create synchronization risk across `enum sc7280_functions`, `*_groups[]`, `sc7280_functions[]`, and `sc7280_groups[]`.
  - eGPIO handling is embedded into the same per-pin tables as normal muxing; changing function-slot order would break `egpio_func = 9`.
  - Some groups are semantically overloaded, e.g. pins serving both QDSS and eGPIO, or shared display/SDC/QSPI alternatives, making board-level conflicts easy to express incorrectly in DT.
- Study notes: this file is a representative “full-size” modern Qualcomm TLMM description. It is especially useful for studying how optional dedicated pins (`UFS_RESET`, `SDC1_*`, `SDC2_*`) coexist with a large GPIO namespace and an eGPIO extension block.
