# Research: sources/bpf-next/drivers/soc/qcom/pmic_glink.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/pmic_glink.c`
- Core Qualcomm PMIC GLINK transport driver. It bridges an RPMsg endpoint to multiple logical clients and exposes them as auxiliary devices (`altmode`, `power-supply`, `ucsi`) while optionally tracking charger PD availability through PDR.
- Important symbols: `struct pmic_glink`, `struct pmic_glink_client`, `devm_pmic_glink_client_alloc()`, `pmic_glink_client_register()`, `pmic_glink_send()`, `pmic_glink_rpmsg_callback()`, `pmic_glink_probe()`. Transport availability is derived from both RPMsg endpoint presence and PDR state.
- Dependencies/integration: RPMsg, auxiliary bus, PDR helper, DT match data (`struct pmic_glink_data`), and client-facing API from `<linux/soc/qcom/pmic_glink.h>`. The platform driver creates auxiliary children; the RPMsg driver attaches later and populates `pg->ept`.
- State handling is centralized in `pmic_glink_state_notify_clients()`: clients are reported UP only when the endpoint exists and, if applicable, the tracked service is UP. The RPMsg `driver_data` bit distinguishes endpoints that need PDR gating from ones that do not.
- Risks/study notes: `__pmic_glink` is a process-wide singleton, so the design does not support multiple concurrent PMIC GLINK instances. Client callbacks (`cb` and `pdr_notify`) are invoked while holding `client_lock` spinlock in some paths, so they must not sleep. Transport send retries `-EAGAIN` for up to 5 seconds.
