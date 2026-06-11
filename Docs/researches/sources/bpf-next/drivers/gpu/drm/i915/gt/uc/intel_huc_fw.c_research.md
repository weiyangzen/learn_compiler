# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.c

Source group: `group-001684-5651ab69e2b9`
Grouped report: `Docs/researches/groups/group-001684-5651ab69e2b9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.c`
- Purpose: HuC firmware-format handling and firmware load/auth transport helpers. Covers GSCCS/PXP auth messaging, GSC-enabled binary parsing, GSC load/auth, and DMA upload.
- Important symbols: `intel_huc_fw_auth_via_gsccs()` builds `mtl_huc_auth_msg_in/out` in a GGTT-backed packet buffer and polls for multipart GSC replies; `intel_huc_fw_get_binary_info()` parses GSC CPD headers to extract HuC version metadata and optional legacy `huc_fw` DMA offset; `intel_huc_fw_load_and_auth_via_gsc()` delegates to PXP-mediated load/auth; `intel_huc_fw_upload()` is the legacy DMA uploader.
- ABI/binary-tooling relevance: high. The file hardcodes message structures sent to GSC/PXP and parses binary container layout (`intel_gsc_cpd_header_v2`, `intel_gsc_cpd_entry`, CSS header validation). This is where firmware packaging details enter driver control flow.
- Dependencies: GSC transport helpers, PXP HuC load path, GGTT/VMA mapping, firmware object metadata (`vma_res.start`, `obj->base.size`), and Intel GSC header definitions.
- Integration role: backend used by `intel_huc.c` during both init and auth. It bridges firmware blobs and the hardware-specific auth transports.
- Risks: malformed or mismatched firmware blobs are explicitly handled, but parsing and message-size validation are fragile by nature. The GSCCS auth loop retries on `GSC_OUTFLAG_MSG_PENDING`; wrong buffer sizing or protocol skew would break authentication.
- Study notes: the most useful flow is `intel_huc_fw_get_binary_info()` for firmware format expectations, then `intel_huc_fw_auth_via_gsccs()` for on-wire auth behavior.
