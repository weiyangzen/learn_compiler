# Research: sources/bpf-next/drivers/usb/misc/qcom_eud.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/qcom_eud.c`
- Purpose: Qualcomm EUD driver that toggles emergency USB debug/download hardware and coordinates USB role switching based on EUD events.
- Important symbols/config: register offsets like `EUD_REG_CSR_EUD_EN`, `EUD_REG_SW_ATTACH_DET`, interrupt bits `EUD_INT_VBUS`, `EUD_INT_SAFE_MODE`, `EUD_INT_PET_EUD`, sysfs attribute `enable`, and `struct eud_chip`.
- Dependencies: platform MMIO, a second secure-mode-manager MMIO region written through `qcom_scm_io_writel()`, threaded IRQ handling, and the generic USB role-switch framework.
- Integration role: `enable_store()` turns EUD on/off, the hard IRQ distinguishes VBUS vs safe-mode events, `pet_eud()` re-arms attachment detection, and the threaded IRQ flips the role switch between `USB_ROLE_DEVICE` and `USB_ROLE_HOST`.
- Risks: disabling via sysfs does not visibly clear `chip->enabled`, so `enable_show()` can report stale state after a successful disable; `enable_irq_wake()` return is ignored; `device_init_wakeup()` is only called with `false` in remove, not enabled in probe in the visible code.
- Study notes: the driver mixes ordinary MMIO writes with secure monitor writes, so two protection domains are involved in what looks like a single enable/disable operation.
