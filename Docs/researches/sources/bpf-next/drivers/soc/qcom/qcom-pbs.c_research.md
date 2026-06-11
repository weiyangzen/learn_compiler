# Research: sources/bpf-next/drivers/soc/qcom/qcom-pbs.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom-pbs.c`
- Qualcomm PBS helper driver for triggering predefined PMIC PBS RAM sequences through scratch registers and a software trigger bit. It also exposes a phandle-based lookup API for client drivers.
- Important symbols: `struct pbs_dev`, `qcom_pbs_trigger_event()`, `qcom_pbs_wait_for_ack()`, `get_pbs_client_device()`, and `qcom_pbs_probe()`. Trigger flow is bit-oriented: set request bit in `SCRATCH1`, assert `SW_TRIG`, wait for corresponding bit in `SCRATCH2`, and treat `0xFF` as NACK/error.
- Dependencies/integration: parent regmap, DT `"qcom,pbs"` phandle from consumers, and `device_link_add()` to keep the supplier around. The driver is small and is intended to be reused by other Qualcomm PMIC-side client drivers.
- Concurrency is serialized with `pbs->lock`, which matters because the scratch registers are shared mailbox-like state. Probe only captures the base offset (`reg`) and parent regmap; all policy is in the exported trigger helper.
- Risks/study notes: error handling is mostly register-level and synchronous; partial progress across multiple bits in one bitmap can leave some sequences already executed before a later failure. `pbs->link` stores only one pointer even though multiple consumers may call `get_pbs_client_device()`, so the field is not a full consumer registry.
