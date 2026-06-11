# Research: sources/bpf-next/drivers/nvme/target/pr.c

Source group: `group-002937-f11b9e3bde35`
Grouped report: `Docs/researches/groups/group-002937-f11b9e3bde35_research.md`

## `sources/bpf-next/drivers/nvme/target/pr.c`
- Purpose: implements NVMe persistent reservation support for target namespaces, including registration, acquire/preempt/release/report commands and reservation notification logging.
- Important symbols/configuration: `nvmet_pr_find_registrant`, `nvmet_pr_register/unregister/replace`, `nvmet_pr_acquire/preempt/release/clear`, `nvmet_execute_pr_*`, `nvmet_pr_check_cmd_access`, `nvmet_ctrl_init_pr`, `nvmet_pr_init_ns`; `nvmet_pr_log_mgr` and `nvmet_execute_get_log_page_resv` manage per-controller reservation event logs; per-controller namespace references are tracked by `struct nvmet_pr_per_ctrl_ref`.
- Dependencies: heavy use of RCU, semaphore-based exclusion (`pr_sem`), xarray, kfifo, completions, and core request helpers from `nvmet.h`. It also depends on host identity via `ctrl->hostid`.
- Integration role: fills in the PR API declared in `nvmet.h`. Core request parsing can route reservation opcodes here, and normal I/O access checks can call `nvmet_pr_check_cmd_access` to enforce reservation policy before execution.
- Risks: this code mixes RCU list traversal with mutation and uses asynchronous “preempt and abort” behavior that waits on per-controller refs. Correctness depends on careful lifetime handling of registrants and `pc_ref`s. Notification-mask semantics are inverted-looking in helpers such as `nvmet_pr_resv_released`/`preempted` because they return early when the bit is set; that is worth double-checking when studying behavior.
- Study notes: the key conceptual split is registration state vs current holder state. `holder` may point into the registrant list and gets replaced via RCU-safe copying when the holder’s attributes change. `nvmet_pr_check_cmd_access` shows how each reservation type gates reads/writes for non-holder or non-registrant hosts.
