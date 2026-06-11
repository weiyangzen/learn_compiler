# Research: sources/bpf-next/drivers/scsi/elx/libefc_sli/sli4.h

Source group: `group-003198-b4c4328f3551`
Grouped report: `Docs/researches/groups/group-003198-b4c4328f3551_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc_sli/sli4.h`
- Purpose: firmware/MMIO ABI header for the SLI-4 layer. It defines register offsets, bit masks, mailbox/common/FC opcodes, queue/WQE/CQE layouts, driver state structs, and exported function prototypes.
- Important symbols: register/doorbell helpers (`sli_bmbx_write_hi()`, `sli_format_*_db_data()`), generic request/response headers (`struct sli4_rqst_hdr`, `struct sli4_rsp_hdr`), payload sizing macros (`SLI4_RQST_CMDSZ`, `SLI4_RQST_PYLD_LEN*`), queue/resource state (`struct sli4_queue`, `struct sli4_extent`, `struct sli4_queue_info`, `struct sli4_params`, `struct sli4`), and the large set of mailbox/WQE/CQE structs that define the hardware contract.
- Dependencies: `linux/pci.h`, `linux/delay.h`, FC protocol headers, and `efc_common.h`. The whole header assumes little-endian field encoding, DMA-addressed buffers, and exact struct layout.
- Integration role: shared contract between `sli4.c` and the rest of the driver. Almost every command path in `sli4.c` is just populating one of these structs and setting the corresponding flag macros.
- Risks/design constraints: these structs are ABI, so field ordering and widths are semantically significant; many operations depend on raw shift/mask macros rather than typed accessors; helpers like `sli_get_max_sgl()` and `sli_convert_mask_to_count()` encode assumptions about supported firmware encodings; invariants such as power-of-two queue lengths are used by implementation but not expressed in the types.
- Study notes: use this as the opcode/format map while reading `sli4.c`. The inline helpers are the quickest way to understand how queue doorbells, mailbox addresses, and config bitfields are encoded.
