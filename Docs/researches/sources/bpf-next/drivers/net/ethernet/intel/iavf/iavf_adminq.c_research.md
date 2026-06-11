# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq.c

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq.c`
- Purpose: low-level Admin Queue implementation for the VF, covering ASQ/ARQ ring allocation, DMA buffer provisioning, register setup, command submission, completion polling, and event dequeueing.
- Important symbols: `iavf_init_adminq()` / `iavf_shutdown_adminq()` manage AQ lifetime; `iavf_asq_send_command()` is the core send path; `iavf_clean_asq()` reclaims sent descriptors and runs callbacks; `iavf_clean_arq_element()` consumes PF events/messages.
- Dependencies/config: relies on `iavf_allocate_dma_mem`, `iavf_allocate_virt_mem`, register macros such as `IAVF_VF_ATQ*`/`ARQ*`, `struct libie_aq_desc`, and the AQ metadata types from `iavf_adminq.h`.
- Integration role: this is the transport layer beneath virtchnl and all other PF communication; every VF request and asynchronous PF notification rides these queues.
- Risks: manual descriptor-ring management, DMA buffer reuse, async/postpone semantics, and timeout/error translation are the critical correctness areas; AQ init/shutdown must leave hardware registers and software counts consistent.
- Study notes: trace `iavf_asq_send_command()` in detail; it shows how the VF maps a logical command into descriptor flags, optional indirect buffers, tail bump, timeout handling, and status extraction.
