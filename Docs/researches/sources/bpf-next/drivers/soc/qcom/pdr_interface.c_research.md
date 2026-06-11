# Research: sources/bpf-next/drivers/soc/qcom/pdr_interface.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/pdr_interface.c`
- QMI-based helper for Protection Domain Restart and service-state tracking via Qualcomm Service Registry. It manages service lookup, notifier registration, indication ACKs, and explicit PD restart requests.
- Important symbols: `struct pdr_handle`, `struct pdr_service`, `pdr_handle_alloc()`, `pdr_handle_release()`, `pdr_add_lookup()`, `pdr_restart_pd()`, plus work items `pdr_locator_work`, `pdr_notifier_work`, and `pdr_indack_work`. State changes are surfaced through a caller-provided callback.
- Dependencies/integration: QMI locator and notifier services (`qmi_handle`, `qmi_txn`, `qmi_add_lookup`, `qmi_send_request`), QRTR addresses, and message layouts from `pdr_internal.h`. Client drivers register service name/path pairs and then react to asynchronous state callbacks.
- The code separates three flows: resolving a service path to an instance through the locator service, registering as a listener on the notifier service, and acknowledging `SERVREG_STATE_UPDATED_IND` only after the client callback has had a chance to release resources.
- Risks/study notes: work/list synchronization is subtle. `indack_list` traversal in `pdr_indack_work()` is not locked for the whole walk while new indications can be added concurrently. `pdr_handle_release()` frees lookup entries and destroys workqueues/QMI handles, but does not explicitly drain/free any remaining `indack_list` nodes. Callback invocation is serialized with `status_lock`, so consumers should keep their handler short.
