# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_hdmi_i2c.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_hdmi_i2c.c`
- Purpose: dedicated HDMI controller I2C adapter driven by HDMI block interrupts, primarily for EDID reads.
- Key symbols/config: `struct hdmi_i2c_dev` tracks current message, completion, and status; `oaktrail_hdmi_i2c_access()` enables HDMI I2C, installs IRQ bits, and dispatches to `xfer_read()`/`xfer_write()`; ISR `oaktrail_hdmi_i2c_handler()` services buffer-full and transaction-done conditions; fixed adapter number is `3`.
- Dependencies/integration/risks: depends on `oaktrail_hdmi_dev->regs` MMIO from HDMI setup and uses `request_irq()` on the HDMI PCI device IRQ; `oaktrail_hdmi_get_modes()` in the HDMI file looks up adapter 3. Risks: write transfers are stubbed out; `xfer_read()` loops on completion timeout without checking a failure path; adapter is a global static object, so multi-device reentrancy is limited by design.
