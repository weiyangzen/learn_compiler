# Research: sources/bpf-next/drivers/remoteproc/qcom_wcnss_iris.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_wcnss_iris.c`
- Purpose: Helper driver for the WCNSS “iris” child node, managing XO clock and RF-related regulator supplies for supported WCN36xx/WCN36x0 variants.
- Important symbols/configuration: `struct qcom_iris` wraps an embedded device, XO clock, and regulator bulk array. `struct iris_data` tables describe regulator requirements and whether the parent should use 48 MHz XO. `qcom_iris_probe()` creates a child device from the `iris` OF node, matches compatible data, acquires clock/regulators, programs voltage/load, and reports `use_48mhz_xo` back to the parent. `qcom_iris_enable()/disable()` are simple enable/disable helpers.
- Dependencies: Device-model APIs, OF matching, clock and regulator bulk APIs, `wcnss_vreg_info` from the header.
- Integration role: Instantiated manually by `qcom_wcnss_probe()` rather than as a standalone platform driver; acts as a resource container for the main WCNSS loader.
- Risks and study notes: Lifetime is manual (`device_add`/`device_del` with custom release). Errors after `device_add()` must go through `put_device()`. There is no independent IRQ or runtime PM logic here; it is purely subordinate to the WCNSS parent.
