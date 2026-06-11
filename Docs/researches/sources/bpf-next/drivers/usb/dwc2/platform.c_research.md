# Research: sources/bpf-next/drivers/usb/dwc2/platform.c

Source group: `group-003409-85fd72afa573`
Grouped report: `Docs/researches/groups/group-003409-85fd72afa573_research.md`

## `sources/bpf-next/drivers/usb/dwc2/platform.c`
- Purpose: primary platform/OF/ACPI driver for DWC2. It owns probe/remove/shutdown/suspend/resume, low-level clocks/regulators/PHY/reset handling, core identification/reset, IRQ registration, DRD/gadget/HCD bring-up, and power-state restoration.
- Important symbols: `dwc2_driver_probe()` is the main bring-up sequence; `dwc2_lowlevel_hw_init()`, `dwc2_lowlevel_hw_enable()`, `dwc2_lowlevel_hw_disable()` manage resets, PHYs, clocks, and supplies; `dwc2_get_dr_mode()`, `dwc2_check_core_version()`, and `dwc2_check_core_endianness()` validate runtime assumptions; PM paths are `dwc2_suspend()` / `dwc2_resume()`.
- Configuration-sensitive behavior: branches on compiled host/peripheral support, detected hardware host/device/OTG capability, `dr_mode`, STM32 ID/VBUS quirk (`activate_stm_id_vb_detection`), wakeup/PHY-reset device properties, role-switch presence, and power-down state (`hibernated`, `in_ppd`, clock gating).
- Dependencies: platform resources, reset/clk/regulator/PHY frameworks, USB DR-mode/UDC helpers, DWC2 core functions (`dwc2_core_reset`, `dwc2_get_hwparams`, `dwc2_init_params`, `dwc2_hcd_init`, `dwc2_gadget_init`, `dwc2_drd_init`, backup/restore helpers). It also uses `dwc2_of_match_table` and `dwc2_acpi_match` from `params.c`.
- Integration role: this is the outer orchestration layer tying together parameter discovery, host/gadget subdrivers, debugfs, IRQs, and PM. All host queue/interrupt logic only exists after this file sets `hsotg` state, MMIO mapping, `params`, and IRQ handler.
- Risks: probe ordering is strict: enable low-level HW, validate ID/version, reset, read hardware params, request IRQ, force dr_mode, then init params and role subsystems. Suspend/resume has several quirk-driven register override paths and must restore mode bits and critical registers if the power domain lost context.
- Study notes: map the probe sequence step-by-step; it explains where `hsotg->params`, `hw_params`, `irq`, `role_sw`, and low-level resource flags are initialized. For PM analysis, pair `dwc2_suspend()` with `dwc2_resume()` and note the `gr_backup.valid` gate.
