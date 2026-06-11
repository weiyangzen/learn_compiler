# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs_send.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_algs_send.c`
Shared message-submission and backlog logic for symmetric/asymmetric/compression algorithms. It offers retry-based sending for non-backlog requests and queue-based deferred sending when `CRYPTO_TFM_REQ_MAY_BACKLOG` is set.

Key functions are `qat_alg_send_message_retry`, `qat_alg_send_backlog`, `qat_alg_try_enqueue`, and `qat_alg_send_message_maybacklog`. Study notes: it uses transport-level `adf_ring_nearly_full` heuristics before enqueue, and backlog fairness is simple FIFO with no admission control beyond ring availability.
