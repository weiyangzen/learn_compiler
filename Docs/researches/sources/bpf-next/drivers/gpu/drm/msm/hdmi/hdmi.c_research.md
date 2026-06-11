# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi.c

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi.c`
- Purpose: top-level MSM HDMI platform driver handling probe, component binding, IRQ dispatch, runtime PM, resource acquisition, and linkage to the external HDMI PHY subdevice.
- Important symbols: `msm_hdmi_set_mode()` updates `REG_HDMI_CTRL` under `reg_lock`; `msm_hdmi_irq()` fans out HPD, DDC, and HDCP interrupts; `msm_hdmi_init()` creates the ordered workqueue, I2C adapter, and optional HDCP controller; `msm_hdmi_modeset_init()` constructs bridge/connector objects and requests the IRQ; `msm_hdmi_dev_probe()` acquires MMIO, regulators, clocks, GPIO, PHY, and registers the component.
- Dependencies/configuration: depends on DRM bridge/connector helpers, runtime PM, GPIO, pinctrl, bulk clocks/regulators, and DT `phys` phandle; `msm_hdmi_dt_match[]` maps SoC compatibles to `hdmi_platform_config` clock/regulator lists.
- Integration role: coordinates the split HDMI stack: bridge logic in `hdmi_bridge.c`, audio in `hdmi_audio.c`, DDC/HDCP helpers elsewhere, and PHY control through `struct hdmi_phy`.
- Risks: PHY discovery depends on the PHY platform device already probing; `msm_hdmi_runtime_resume()` does not disable regulators if clock enable fails after default pinctrl selection; `msm_hdmi_set_mode()` temporarily forces HDMI bit handling differently for DVI vs HDMI sinks.
- Study notes: initialization is intentionally split: subdevice probe/bind gathers scarce resources early, while `modeset_init()` creates DRM objects later from the master driver.
