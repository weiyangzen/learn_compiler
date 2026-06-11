# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_els.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_els.c`
Purpose: ELS/CT/BLS construction, send, completion, retry, and cleanup logic. It allocates per-request DMA buffers, formats FC payloads, and maps transport completions into node events.

Important symbols/configuration: `struct efc_els_io_req` lifecycle is managed by `efc_els_io_alloc[_size]`, `_efc_els_io_free`, `efc_els_io_cleanup`, and retry timer helpers. Protocol builders include `efc_send_plogi/flogi/fdisc/prli/logo/adisc/scr`, accept/reject responders, CT namespace requests (`rftid`, `rffid`, `gidpt`), and `efc_send_bls_acc`.

Dependencies/integration: uses `efc->tt.send_els/send_bls`, node counters (`els_req_cnt`, `els_cmpl_cnt`), DMA coherent allocations, and FC protocol structs from kernel headers. Callbacks post SM events back into nodes.

Risks/study notes: buffer ownership is subtle: request and response DMA are freed only when the ELS IO refcount drops. Retry behavior is limited to certain reject/local-reject cases. `efc_send_ct_rsp()` fills the response in `io.rsp.virt` but transmits based on the same `efc_disc_io` structure; study that path if debugging CT replies. The module is also sensitive to `node->els_io_enabled`.
