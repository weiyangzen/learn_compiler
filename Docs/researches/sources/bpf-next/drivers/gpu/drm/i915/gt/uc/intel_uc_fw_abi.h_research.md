# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw_abi.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw_abi.h`
- Purpose: defines the firmware CSS header layout that the driver parses for DMA-loaded GuC/HuC images.
- Important symbols/config: `struct uc_css_header` documents header/uCode/RSA/modulus/exponent layout and carries size fields in dwords, timestamps, version fields, `vf_version`, optional `private_data_size`, and `header_info`; `static_assert(sizeof(struct uc_css_header) == 128)` fixes binary ABI size.
- Dependencies/integration: used by firmware validation/parsing in `intel_uc_fw.c`; version bitfields like `CSS_SW_VERSION_UC_MAJOR` are decoded with `FIELD_GET`.
- Risks/study notes: comments explicitly allow truncated blobs without modulus/exponent; from DG2 onward GSC-managed HuC uses a different outer format, so this ABI only covers the CSS portion that may still appear inside those binaries.
