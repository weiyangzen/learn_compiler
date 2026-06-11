# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2.h

Source group: `group-003239-bc1458120db7`
Grouped report: `Docs/researches/groups/group-003239-bc1458120db7_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2.h`
Purpose: protocol/ABI header for Broadcom/LSI MPI v2.x controllers. It defines on-wire/on-register layouts, message functions, IOC statuses, queue descriptors, and scatter-gather element formats used by the driver/firmware interface.

Important symbols/configuration: version macros (`MPI2_VERSION_*`, `MPI25_VERSION`, `MPI26_VERSION`, `MPI2_HEADER_VERSION`); IOC state and fault ranges; `MPI2_SYSTEM_INTERFACE_REGS` plus MMIO offsets; request/reply descriptor structs and unions; message function codes such as `MPI2_FUNCTION_SMP_PASSTHROUGH`, `MPI2_FUNCTION_IO_UNIT_CONTROL`, `MPI2_FUNCTION_MCTP_PASSTHROUGH`; IOC status codes; common request/reply headers; MPI and IEEE SGE structs/unions plus flag/length manipulation macros.

Dependencies: relies on kernel-style integer typedefs (`U8/U16/U32/U64`) supplied elsewhere. Driver code consuming this header must also handle endian conversion correctly because these definitions are ABI shapes, not host-native business objects.

Integration role: this header is foundational binary-tooling material. It defines the exact structure layouts and bitfields that higher driver code uses for MMIO register access, request queue posting, reply decoding, and DMA SGL construction.

Risks: ABI correctness is critical; any field-size, bit-shift, or constant mismatch would corrupt controller communication. The header mixes MPI 2.0, 2.5, and 2.6 variants, so using the wrong family-specific constant or descriptor type on a given product is a real compatibility hazard. Several macros are explicitly read-modify-write (`MPI2_pSGE_SET_*`), which is easy to misuse if fields are not zero-initialized first.

Study notes: the most valuable anchors are `MPI2_SYSTEM_INTERFACE_REGS` for register programming, the request/reply descriptor unions for queue formats, and the SGE flag macros for DMA list construction. The long version history is also a compatibility map showing which features/constants were added in later protocol revisions.
