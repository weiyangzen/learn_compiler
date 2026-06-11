# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_queue_pair.h

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_queue_pair.h`
- Purpose: declarations and ABI structs for queue-pair allocation, attach metadata, page-store compatibility, and exported broker/client APIs.
- Important symbols: `struct vmci_qp_alloc_info`, `vmci_qp_set_va_info`, `vmci_qp_page_file_info`, and `vmci_qp_dtch_info` are ioctl-facing layouts; `struct vmci_qp_page_store` abstracts guest backing memory reference; `VMCI_QP_PAGESTORE_IS_WELLFORMED` is a minimal validity check.
- Dependencies: includes `vmci_context.h` because broker APIs are context-aware.
- Integration role: contract surface between host ioctl layer, guest/backend code, and clients using exported queue-pair APIs.
- Risks: compatibility comments around `vmci_qp_page_file_info.version` are important; field layout changes affect VMX interoperability.
- Study notes: the header documents the older page-file-based VMX flow vs newer UVA-backed flow, which explains the branching in the `.c` implementation.
