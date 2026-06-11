# Research: sources/bpf-next/drivers/gpu/drm/amd/include/amd_cper.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_cper.h`
Purpose: packed definitions for AMD-specific CPER record construction/parsing, covering generic CPER headers plus AMD crashdump and non-standard error sections.

Important symbols/configuration: revision constants (`CPER_HDR_REV_1`, `CPER_SEC_*`), GUIDs for notify types and section types (`CPER_NOTIFY_MCE`, `AMD_CRASHDUMP`, `AMD_GPU_NONSTANDARD_ERROR`, etc.), severity enum `cper_error_severity`, ACA register enum `cper_aca_reg`, and packed record/section structs like `cper_hdr`, `cper_sec_desc`, `cper_sec_nonstd_err`, `cper_sec_crashdump_fatal`, and `cper_sec_crashdump_boot`. `CPER_MAX_OAM_COUNT` bounds boot crashdump message slots.

Dependencies: `<linux/uuid.h>` for `guid_t` and `GUID_INIT`.

Integration role: binary tooling/firmware error-reporting boundary for amdgpu RAS/crashdump flows. The structures are suitable for serializing exact CPER payloads into firmware- or OS-consumable error records.

Risks: heavy use of packed structs, bitfields, fixed-size char arrays, and magic GUIDs makes this extremely ABI-sensitive. Bitfield layout can be compiler-sensitive in general, though in-kernel usage typically assumes the supported toolchain. `record_id` and creator/platform IDs are raw byte arrays, so callers must manage formatting/null-termination explicitly.

Study notes: two section families are visible: non-standard processor-style errors with ACA register dumps, and AMD crashdump sections split into fatal and boot contexts. `CPER_CTX_TYPE_CRASH` and `CPER_CTX_TYPE_BOOT` likely select which body layout to emit.
