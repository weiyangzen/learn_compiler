# Research: sources/bpf-next/drivers/scsi/esas2r/atioctl.h

Source group: `group-003198-b4c4328f3551`
Grouped report: `Docs/researches/groups/group-003198-b4c4328f3551_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/atioctl.h`
- Purpose: vendor/private management ABI for `esas2r`, covering ATTO “Express” ioctls, CSMI compatibility payloads, HBA/VDA control messages, SMP passthrough, firmware transfer, trace, diagnostics, and device metadata queries.
- Important symbols: top-level envelope types are `struct atto_express_ioctl_header`, `struct atto_express_ioctl`, `struct atto_ioctl`, `struct atto_ioctl_vda`, `struct atto_ioctl_smp`, and `struct atto_csmi`. Dispatch keys are the many `EXPRESS_IOCTL_*`, `ATTO_FUNC_*`, `CSMI_CC_*`, and per-command version constants. Many payload structs are `__packed` and some use trailing variable data (`contents[]`, `version_info[]`, `data[1]`).
- Dependencies: includes `atvda.h`; ABI also depends on exact Linux integer widths and packed-layout semantics.
- Integration role: defines the binary contract between userspace tooling and the driver’s ioctl path. It is the schema catalog for firmware download/upload, pass-through transport commands, RAID/HBA inquiry, PHY control, trace upload, and ATTO-specific VDA management.
- Risks visible in the header: very large fixed payloads (`image[0x80000]`, 1020-byte SMP/SSP/STP buffers) make size validation essential; multiple unions and versioned command families mean parsing must be driven by `function`/`version`/`data_length`; `__packed` nested structs increase compat/alignment fragility; comments already note that some extended fields require caller/driver length checks for compatibility.
- Study notes: read this header from the outer envelope inward. First identify the ioctl number and top-level family, then use the matching `function`/`version` field to select the active payload struct.
