# Research: sources/bpf-next/drivers/nvme/host/pr.c

Source group: `group-002934-527e96c243ac`
Grouped report: `Docs/researches/groups/group-002934-527e96c243ac_research.md`

## `sources/bpf-next/drivers/nvme/host/pr.c`
- Purpose: NVMe persistent reservation bridge between the block-layer `pr_ops` API and NVMe reservation admin commands.
- Important symbols/configuration: `nvme_pr_type_from_blk` and `block_pr_type_from_nvme` translate reservation types; `__nvme_send_pr_command` builds raw commands; `nvme_status_to_pr_err` converts NVMe completion status into block PR status codes.
- Command routing: namespace-head devices use `nvme_send_ns_head_pr_command`, which SRCU-protects path selection and submits through a live path; single-path namespaces use `nvme_send_ns_pr_command`; both stamp `nsid` before `nvme_submit_sync_cmd`.
- Reservation operations: register/reserve/preempt/clear/release build the NVMe command dwords and payload structures (`nvmet_pr_*_data`) directly, including ignore-key and persist-through-power-loss bits where applicable.
- Report/readback path: `nvme_pr_resv_report` prefers extended data structures and falls back on `NVME_SC_HOST_ID_INCONSIST`; `nvme_pr_read_keys` and `nvme_pr_read_reservation` parse either extended or legacy layouts and retry if registration counts changed mid-read.
- Dependencies/integration role: depends on block PR APIs, namespace path management, synchronous NVMe command submission, and reservation report structure definitions from NVMe headers; exported as `const struct pr_ops nvme_pr_ops`.
- Risks: path lookup can fail with `-EWOULDBLOCK`; report parsing depends on wire-format choice and controller behavior; the two-stage read in `nvme_pr_read_reservation` explicitly handles concurrent registration changes but still reflects a moving target.
- Study notes: this file is small and mostly declarative; the high-value read is the mapping between block-layer semantics and NVMe cdw10/cdw11/action fields, plus the retry/fallback behavior in reservation reports.
