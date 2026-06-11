## `sources/bpf-next/drivers/scsi/elx/libefc_sli/sli4.c`
- Purpose: concrete SLI-4 implementation for Broadcom FC adapters. It owns bootstrap mailbox command submission, queue creation/destruction, WQE construction, CQE/ACQE parsing, controller discovery/setup/reset, and software tracking of firmware resource IDs.
- Important symbols: `sli_config_cmd_init()` is the common mailbox payload builder; queue lifecycle centers on `__sli_queue_init()`, `__sli_create_queue()`, `sli_queue_alloc()`, `sli_queue_free()`, `sli_fc_rq_alloc()`, `sli_fc_rq_set_alloc()`, and `sli_cq_alloc_set()`. WQE builders cover abort/ELS/FCP/CT/BLS/send-sequence paths (`sli_abort_wqe()`, `sli_els_request64_wqe()`, `sli_fcp_*`, `sli_gen_request64_wqe()`, `sli_xmit_*`). Setup/reset flows are `sli_setup()`, `sli_init()`, `sli_reset()`, `sli_fw_reset()`, `sli_teardown()`.
- Dependencies: strongly coupled to `sli4.h` layouts/macros, Linux DMA/MMIO/PCI helpers (`dma_alloc_coherent`, `readl`, `writel`, `pci_read_config_dword`), kernel timing/bitmaps/spinlocks, Fibre Channel constants from included FC headers, and logging/DMA wrapper types from `efc_common.h`.
- Integration role: this is the hardware-facing transport core under the rest of the `libefc_sli` stack. Upper layers can request queues, resource IDs, mailbox commands, and FC I/O WQEs without touching register formats or firmware ABI details.
- Risks visible in code: queue wrap uses `index = (index + 1) & (length - 1)` with no local enforcement that `length` is a power of two; `__sli_queue_init()` takes `align` but ignores it; `sli_get_ctrl_attributes()` unconditionally uses `sli4->vpd_data.virt` even though `sli_setup()` treats VPD DMA allocation failure as non-fatal; `sli_cmd_common_set_features()` copies `param_len` bytes into a fixed `params[8]` array with no local bound check; several setup/config allocation failures return early and rely on caller cleanup discipline.
- Study notes: follow `sli_setup() -> sli_request_features(query) -> sli_get_config()` first, then queue bring-up (`sli_cmd_common_create_*` + `__sli_create_queue()`), then CQE dispatch (`sli_cq_parse()` / `sli_fc_cqe_parse()`). IF_TYPE 6 vs non-6 behavior matters for doorbells and EQ/CQ phase handling.

## `sources/bpf-next/drivers/scsi/elx/libefc_sli/sli4.h`
- Purpose: firmware/MMIO ABI header for the SLI-4 layer. It defines register offsets, bit masks, mailbox/common/FC opcodes, queue/WQE/CQE layouts, driver state structs, and exported function prototypes.
- Important symbols: register/doorbell helpers (`sli_bmbx_write_hi()`, `sli_format_*_db_data()`), generic request/response headers (`struct sli4_rqst_hdr`, `struct sli4_rsp_hdr`), payload sizing macros (`SLI4_RQST_CMDSZ`, `SLI4_RQST_PYLD_LEN*`), queue/resource state (`struct sli4_queue`, `struct sli4_extent`, `struct sli4_queue_info`, `struct sli4_params`, `struct sli4`), and the large set of mailbox/WQE/CQE structs that define the hardware contract.
- Dependencies: `linux/pci.h`, `linux/delay.h`, FC protocol headers, and `efc_common.h`. The whole header assumes little-endian field encoding, DMA-addressed buffers, and exact struct layout.
- Integration role: shared contract between `sli4.c` and the rest of the driver. Almost every command path in `sli4.c` is just populating one of these structs and setting the corresponding flag macros.
- Risks/design constraints: these structs are ABI, so field ordering and widths are semantically significant; many operations depend on raw shift/mask macros rather than typed accessors; helpers like `sli_get_max_sgl()` and `sli_convert_mask_to_count()` encode assumptions about supported firmware encodings; invariants such as power-of-two queue lengths are used by implementation but not expressed in the types.
- Study notes: use this as the opcode/format map while reading `sli4.c`. The inline helpers are the quickest way to understand how queue doorbells, mailbox addresses, and config bitfields are encoded.

## `sources/bpf-next/drivers/scsi/esas2r/Kconfig`
- Purpose: introduces the single build-time knob for the ATTO ExpressSAS RAID driver.
- Important configuration: `config SCSI_ESAS2R` is `tristate`, so the driver can be built-in, modular, or omitted. It depends only on `PCI && SCSI`.
- Dependencies: pure Kconfig metadata; no selects or secondary options are visible here.
- Integration role: gates compilation/linking of the entire `drivers/scsi/esas2r` subtree.
- Risks/study notes: this entry is intentionally minimal, so feature toggles, debug controls, or optional subcomponents are not exposed here. The help text narrows visible hardware scope to ATTO ExpressSAS R6xx SAS/SATA RAID controllers.

## `sources/bpf-next/drivers/scsi/esas2r/Makefile`
- Purpose: kbuild recipe for the `esas2r` driver.
- Important symbols: `obj-$(CONFIG_SCSI_ESAS2R) += esas2r.o` and the composite object list in `esas2r-objs`.
- Dependencies: standard kernel composite-object build flow.
- Integration role: gives the internal module decomposition: `esas2r_log`, `disc`, `flash`, `init`, `int`, `io`, `ioctl`, `targdb`, `vda`, and `main` all link into one driver object.
- Study notes: this is a good browsing roadmap. The presence of separate `ioctl` and `vda` objects aligns with the large management ABI surface in `atioctl.h`.

## `sources/bpf-next/drivers/scsi/esas2r/atioctl.h`
- Purpose: vendor/private management ABI for `esas2r`, covering ATTO “Express” ioctls, CSMI compatibility payloads, HBA/VDA control messages, SMP passthrough, firmware transfer, trace, diagnostics, and device metadata queries.
- Important symbols: top-level envelope types are `struct atto_express_ioctl_header`, `struct atto_express_ioctl`, `struct atto_ioctl`, `struct atto_ioctl_vda`, `struct atto_ioctl_smp`, and `struct atto_csmi`. Dispatch keys are the many `EXPRESS_IOCTL_*`, `ATTO_FUNC_*`, `CSMI_CC_*`, and per-command version constants. Many payload structs are `__packed` and some use trailing variable data (`contents[]`, `version_info[]`, `data[1]`).
- Dependencies: includes `atvda.h`; ABI also depends on exact Linux integer widths and packed-layout semantics.
- Integration role: defines the binary contract between userspace tooling and the driver’s ioctl path. It is the schema catalog for firmware download/upload, pass-through transport commands, RAID/HBA inquiry, PHY control, trace upload, and ATTO-specific VDA management.
- Risks visible in the header: very large fixed payloads (`image[0x80000]`, 1020-byte SMP/SSP/STP buffers) make size validation essential; multiple unions and versioned command families mean parsing must be driven by `function`/`version`/`data_length`; `__packed` nested structs increase compat/alignment fragility; comments already note that some extended fields require caller/driver length checks for compatibility.
- Study notes: read this header from the outer envelope inward. First identify the ioctl number and top-level family, then use the matching `function`/`version` field to select the active payload struct.
