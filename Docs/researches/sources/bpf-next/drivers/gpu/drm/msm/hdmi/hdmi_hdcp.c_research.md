# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_hdcp.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_hdcp.c`
- Purpose: full HDMI HDCP 1.x authentication state machine for MSM HDMI, including sink DDC exchanges, HDCP engine register programming, repeater handling, IRQ-driven completion, and automatic re-auth.
- Important symbols: `struct hdmi_hdcp_ctrl` carries all session state; `enum hdmi_hdcp_state` models lifecycle; `msm_hdmi_hdcp_auth_work()` runs Part I/II auth; `msm_hdmi_hdcp_reauth_work()` tears down and retries; `msm_hdmi_hdcp_scm_wr()` optionally routes HDCP register writes through `qcom_scm_hdcp_req()` when TrustZone owns HDCP.
- Dependencies: `hdmi_read()/hdmi_write()`, `hdmi_qfprom_read()`, `i2c_transfer()` via `msm_hdmi_ddc_read/write()`, workqueues, waitqueues, and QCOM SCM firmware hooks. It also relies on register definitions and HPD/DDC/HDCP blocks declared in `hdmi.h`.
- Integration role: this is the content-protection layer used after HDMI link detection/power-up. `msm_hdmi_hdcp_on/off/init/destroy/irq` are the driver-facing entry points.
- Risks: substantial hardware sequencing complexity; many polling loops with fixed retry budgets; abort/cancel is event-driven and interleaves with workqueue teardown. `msm_hdmi_hdcp_hw_ddc_clean()` is worth re-reading because its `hw_not_ready` break condition looks counterintuitive for a “wait until clean” loop. The `off()` comment says state should be made inactive before reauth observes it, but the actual state assignment happens later.
- Study notes: follow the code in protocol order: AKSV/QFPROM validation, Part I `An/AKSV/BKSV/R0'`, then repeater Part II `BCAPS/BSTATUS/KSV FIFO/V'`. The code also shows the split between software DDC use early in auth and hardware arbitration restored before encryption.
