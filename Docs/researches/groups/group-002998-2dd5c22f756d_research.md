## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx50.c`
- Purpose: SoC-specific pinctrl registration for i.MX50. The file is almost entirely static pad metadata plus a thin `platform_driver` wrapper around the shared i.MX pinctrl core.
- Important symbols/configuration: `enum imx50_pads` assigns stable pad IDs; `imx50_pinctrl_pads[]` mirrors that enum via `IMX_PINCTRL_PIN(...)`; `imx50_pinctrl_info` sets `.pins`, `.npins`, and `.gpr_compatible = "fsl,imx50-iomuxc-gpr"`.
- Dependencies/integration: Binds to DT compatible `"fsl,imx50-iomuxc"` and hands control to `imx_pinctrl_probe()`. Integration is entirely through `pinctrl-imx.h` helpers and Linux platform/of infrastructure.
- Risks/study notes: This is table-driven code, so correctness depends on enum order matching the descriptor array. Reserved pads preserve numbering and hardware ABI but make manual maintenance error-prone.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx51.c`
- Purpose: i.MX51-specific front-end for the generic Freescale/NXP pinctrl core.
- Important symbols/configuration: Very large `enum imx51_pads` includes many `RESERVE*` entries to keep hardware numbering intact; `imx51_pinctrl_info` only supplies `.pins`/`.npins` and does not declare a GPR companion block.
- Dependencies/integration: DT match is `"fsl,imx51-iomuxc"`; `imx51_pinctrl_probe()` is a direct wrapper over `imx_pinctrl_probe()`. No custom callbacks or per-pad logic are implemented here.
- Risks/study notes: The file duplicates pad names in both enum and descriptor array; drift between them is the main maintenance hazard. The long reserved tail indicates this numbering is layout-sensitive, not a compact logical list.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx53.c`
- Purpose: Registers i.MX53 pad inventory with the shared i.MX pinctrl implementation.
- Important symbols/configuration: `enum imx53_pads` covers display, CSI, EIM, LVDS, FEC, PATA, SD, and GPIO pads; `imx53_pinctrl_info` adds `.gpr_compatible = "fsl,imx53-iomuxc-gpr"`.
- Dependencies/integration: Matched by `"fsl,imx53-iomuxc"`, probed through `imx_pinctrl_probe()`, registered at `arch_initcall()` time as `imx53-pinctrl`.
- Risks/study notes: Same table-shape risk as other older i.MX drivers. Presence of GPR compatibility suggests this SoC needs extra general-purpose register integration beyond mux/pad tables.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6dl.c`
- Purpose: SoC description for i.MX6 DualLite pin control, with no custom runtime behavior.
- Important symbols/configuration: `imx6dl_pinctrl_info` exposes the pad table and `.gpr_compatible = "fsl,imx6q-iomuxc-gpr"`, notably reusing the i.MX6Q GPR compatible string.
- Dependencies/integration: DT compatible is `"fsl,imx6dl-iomuxc"`; `platform_driver` registers `imx6dl_pinctrl_probe()` which delegates to the common core.
- Risks/study notes: The shared GPR compatible string is easy to miss and matters when comparing 6DL vs 6Q behavior. Like other descriptor-only files, any numbering mistake silently misroutes pads.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6q.c`
- Purpose: i.MX6Q variant of the generic pinctrl driver, describing pad IDs and registering the platform driver.
- Important symbols/configuration: `enum imx6q_pads` and `imx6q_pinctrl_pads[]` define the pin namespace; `imx6q_pinctrl_info` sets `.gpr_compatible = "fsl,imx6q-iomuxc-gpr"`.
- Dependencies/integration: Matches `"fsl,imx6q-iomuxc"` and uses `imx_pinctrl_probe()` unchanged. The driver name is `"imx6q-pinctrl"`.
- Risks/study notes: This file and `imx6dl.c` are structurally very similar; review differences in pad inventory and GPR string carefully during backports or refactors.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6sl.c`
- Purpose: Describes i.MX6 SoloLite pads and plugs them into the shared Freescale pinctrl core.
- Important symbols/configuration: Pad list is notable for EPDC-heavy coverage; `imx6sl_pinctrl_info` sets `.gpr_compatible = "fsl,imx6sl-iomuxc-gpr"`.
- Dependencies/integration: OF match is `"fsl,imx6sl-iomuxc"`; there is no per-SoC callback beyond the standard probe wrapper.
- Risks/study notes: EPDC/LCD-centric pad set makes this a useful contrast with other i.MX6 variants. Maintenance risk remains mostly data-entry accuracy in the huge static tables.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6sll.c`
- Purpose: i.MX6SLL pinctrl registration, again mostly metadata plus driver boilerplate.
- Important symbols/configuration: `imx6sll_pinctrl_info` includes `.gpr_compatible = "fsl,imx6sll-iomuxc-gpr"`; the `of_match` entry also stores `.data = &imx6sll_pinctrl_info`, though probe ignores match data and passes the global directly.
- Dependencies/integration: Binds to `"fsl,imx6sll-iomuxc"`; unlike some newer files it includes `linux/module.h` and exports `MODULE_*` metadata via the generic platform-driver mechanism only indirectly.
- Risks/study notes: The unused `.data` field in `imx6sll_pinctrl_of_match[]` is worth noticing; it suggests a pattern later generalized in other files but not needed here.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6sx.c`
- Purpose: SoC-specific pad table for i.MX6 SoloX.
- Important symbols/configuration: `imx6sx_pinctrl_info` defines `.gpr_compatible = "fsl,imx6sx-iomuxc-gpr"`; the pad set spans GPIO, CSI, ENET, LCD, NAND, QSPI, RGMII, SD, and USB HSIC.
- Dependencies/integration: Standard `"fsl,imx6sx-iomuxc"` OF match and `imx_pinctrl_probe()` handoff.
- Risks/study notes: Naming is slightly inconsistent in the enum (`MX6Sx_PAD_RESERVE*` vs `MX6SX_PAD_*`), which is harmless in C but easy to stumble over in searches and automated transformations.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6ul.c`
- Purpose: Supports two related pinctrl blocks: main i.MX6UL IOMUXC and i.MX6ULL SNVS/LPSR-style pads, selected via device-tree match data.
- Important symbols/configuration: Two pad enums/arrays exist: `imx6ul_pinctrl_pads[]` and `imx6ull_snvs_pinctrl_pads[]`; `imx6ull_snvs_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID`; `imx6ul_pinctrl_probe()` uses `of_device_get_match_data()` and returns `-ENODEV` if absent.
- Dependencies/integration: OF matches `"fsl,imx6ul-iomuxc"` and `"fsl,imx6ull-iomuxc-snvs"` with per-compatible `.data` pointers. This is one of the first files here where runtime selection matters.
- Risks/study notes: The split main/SNVS support is easy to miss because the file name mentions only `imx6ul`. `ZERO_OFFSET_VALID` is a key quirk for understanding how the common core interprets register offsets.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx7d.c`
- Purpose: Combined driver for normal i.MX7D pads and the separate LPSR pad bank.
- Important symbols/configuration: Two pad enums/arrays and two `imx_pinctrl_soc_info` blocks are defined; `imx7d_lpsr_pinctrl_info` uses `.flags = ZERO_OFFSET_VALID`; probe selects between them via `of_device_get_match_data()`.
- Dependencies/integration: Matches `"fsl,imx7d-iomuxc"` and `"fsl,imx7d-iomuxc-lpsr"`; main info block also sets `.gpr_compatible = "fsl,imx7d-iomuxc-gpr"`.
- Risks/study notes: This file is structurally similar to `imx6ul.c` but for i.MX7D. When studying the core, compare how LPSR/SNVS-style sub-blocks are modeled through separate `soc_info` instances instead of conditional logic inside the core.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx7ulp.c`
- Purpose: i.MX7ULP pinctrl support with a real SoC-specific GPIO-direction hook, not just static metadata.
- Important symbols/configuration: `BM_OBE_ENABLED`, `BM_IBE_ENABLED`, `BM_MUX_MODE`, and `BP_MUX_MODE` describe bit layout in shared mux/config registers; `imx7ulp_pmx_gpio_set_direction()` flips input/output bits in `pin_reg->mux_reg`; `imx7ulp_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID | SHARE_MUX_CONF_REG`, `.gpio_set_direction`, `.mux_mask`, and `.mux_shift`.
- Dependencies/integration: Matches `"fsl,imx7ulp-iomuxc1"` and still relies on generic `imx_pinctrl_probe()` for most behavior. `readl()`/`writel()` are used directly against the core-provided `ipctl->base`.
- Risks/study notes: This is one of the more behavior-rich files in the set. `mux_reg == -1` is explicitly treated as invalid, so offset-to-register mapping in the common core is critical.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8dxl.c`
- Purpose: SCU-managed pinctrl driver for i.MX8DXL, using pin definitions from DT binding headers rather than a local enum.
- Important symbols/configuration: `imx8dxl_pinctrl_info` sets `.flags = IMX_USE_SCU` and routes pinconf/parse operations to `imx_pinconf_get_scu`, `imx_pinconf_set_scu`, and `imx_pinctrl_parse_pin_scu`; probe performs `imx_pinctrl_sc_ipc_init()` before generic probe.
- Dependencies/integration: Depends on `<dt-bindings/pinctrl/pads-imx8dxl.h>` and `<linux/firmware/imx/sci.h>`. OF match is `"fsl,imx8dxl-iomuxc"`, and `MODULE_DEVICE_TABLE` is exported.
- Risks/study notes: This marks a design shift from MMIO-centric pad control to SCU IPC mediation. Failures can occur before probe reaches the generic core if SCU IPC setup fails.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mm.c`
- Purpose: Mainline-style i.MX8M Mini pad registration using a local enum and conventional `soc_info`.
- Important symbols/configuration: `imx8mm_pinctrl_info` sets `.gpr_compatible = "fsl,imx8mm-iomuxc-gpr"`; OF match stores `.data = &imx8mm_pinctrl_info`, though probe passes the global directly.
- Dependencies/integration: Matched by `"fsl,imx8mm-iomuxc"`; includes `module.h` and exports standard module metadata.
- Risks/study notes: This is structurally close to `imx8mn.c`/`imx8mp.c`; differences are mostly pad inventory and compatible strings. The redundant `.data` in match table is a recurring minor pattern.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mn.c`
- Purpose: i.MX8M Nano-specific pinctrl descriptor file.
- Important symbols/configuration: Adds boot-mode pads near the start of the enum; `imx8mn_pinctrl_info` uses `.gpr_compatible = "fsl,imx8mn-iomuxc-gpr"`.
- Dependencies/integration: Standard OF/platform hookup through `"fsl,imx8mn-iomuxc"` and `imx_pinctrl_probe()`.
- Risks/study notes: Extremely similar to `imx8mm.c`; likely easy to introduce copy/paste mistakes during updates. When comparing SoC support, the meaningful content is the pad list, not the control flow.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mp.c`
- Purpose: SoC pad database and registration code for i.MX8M Plus.
- Important symbols/configuration: Extends the 8M family pattern with HDMI-related pads (`HDMI_DDC_*`, `HDMI_CEC`, `HDMI_HPD`); `imx8mp_pinctrl_info` sets `.gpr_compatible = "fsl,imx8mp-iomuxc-gpr"`.
- Dependencies/integration: OF compatible is `"fsl,imx8mp-iomuxc"`; module metadata is provided.
- Risks/study notes: Functionally simple, but the pad inventory now spans HDMI in addition to the familiar ENET/SD/NAND/SAI/ECSPI/I2C/UART groups, so family comparisons should not assume identical capability sets.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8mq.c`
- Purpose: i.MX8MQ pinctrl driver with standard pad tables plus suspend/resume integration.
- Important symbols/configuration: `imx8mq_pinctrl_info` includes `.gpr_compatible = "fsl,imx8mq-iomuxc-gpr"`; the platform driver attaches `.pm = pm_sleep_ptr(&imx_pinctrl_pm_ops)`, which is unique among the files shown here.
- Dependencies/integration: OF match is `"fsl,imx8mq-iomuxc"`; still uses direct `imx_pinctrl_probe()` without match-data selection.
- Risks/study notes: The PM hook is the standout difference. Any study of suspend behavior in the generic i.MX pinctrl stack should include this file because it is the only visible caller wiring in `imx_pinctrl_pm_ops`.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8qm.c`
- Purpose: SCU-backed i.MX8QM pinctrl description, with pin IDs imported from DT binding headers.
- Important symbols/configuration: `imx8qm_pinctrl_info` sets `IMX_USE_SCU` and SCU-specific pinconf/parse callbacks; there is no local enum because all pad constants come from `pads-imx8qm.h`.
- Dependencies/integration: Requires SCU IPC (`imx_pinctrl_sc_ipc_init()`), firmware SCI headers, and the generic SCU-aware core helpers. OF match is `"fsl,imx8qm-iomuxc"`.
- Risks/study notes: Very large static pad list covers many subsystems and voltage-companion control pads. Because SCU owns configuration, debugging pin state likely crosses subsystem boundaries beyond this driver.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8qxp.c`
- Purpose: SCU-managed pinctrl registration for i.MX8QXP.
- Important symbols/configuration: Same SCU pattern as `imx8qm.c`/`imx8dxl.c`: `.flags = IMX_USE_SCU`, SCU pinconf callbacks, and SCU IPC initialization in probe. Pad constants come from `<dt-bindings/pinctrl/pads-imx8qxp.h>`.
- Dependencies/integration: Matches `"fsl,imx8qxp-iomuxc"` and depends on SCI firmware interfaces plus the common i.MX core.
- Risks/study notes: The file mixes conventional peripheral pins with SCU, CSI, MIPI, and QSPI banks in one long descriptor list. Since there is no local enum, binding header stability is part of the ABI surface.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx8ulp.c`
- Purpose: i.MX8ULP support with shared mux/config register semantics and custom GPIO-direction programming.
- Important symbols/configuration: Mirrors `imx7ulp.c` closely: `BM_OBE_ENABLED`, `BM_IBE_ENABLED`, `BM_MUX_MODE`, `BP_MUX_MODE`, plus `imx8ulp_pmx_gpio_set_direction()`; `imx8ulp_pinctrl_info` sets `ZERO_OFFSET_VALID | SHARE_MUX_CONF_REG`, `gpio_set_direction`, `mux_mask`, and `mux_shift`.
- Dependencies/integration: OF match is `"fsl,imx8ulp-iomuxc1"`; module metadata is exported.
- Risks/study notes: This is another behavior-rich file where register bit definitions matter more than the static table alone. It is a good comparison point for studying how ULP families diverge from older i.MX MMIO conventions.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx91.c`
- Purpose: Newer i.MX91 pinctrl front-end with a compact pad set and zero-offset quirk.
- Important symbols/configuration: `imx91_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID` and does not declare a GPR compatible string. Pad coverage includes DAP, GPIO, ENET1/2, SD1/2/3, I2C, UART, PDM, SAI1, and watchdog.
- Dependencies/integration: Standard probe wrapper with OF match `"fsl,imx91-iomuxc"` and module metadata.
- Risks/study notes: Compared with older files, the code is cleaner and shorter, but the absence of `gpr_compatible` is a meaningful configuration difference. `ZERO_OFFSET_VALID` suggests the common core must treat offset `0` as a real register.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx93.c`
- Purpose: i.MX93 pinctrl description, very close in shape to i.MX91 but with GPR support enabled.
- Important symbols/configuration: `imx93_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID` and `.gpr_compatible = "fsl,imx93-iomuxc-gpr"`; pad inventory largely mirrors the i.MX91 set.
- Dependencies/integration: OF compatible is `"fsl,imx93-iomuxc"`; generic probe and module metadata are used.
- Risks/study notes: This file is a strong A/B comparison against `imx91.c`: same modern minimal structure, but different GPR integration. That difference is likely more important than the small naming changes in the pad enum.
