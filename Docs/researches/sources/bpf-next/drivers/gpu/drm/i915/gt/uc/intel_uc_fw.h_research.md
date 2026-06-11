# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.h`
- Purpose: public interface and state model for i915 uC firmware handling.
- Important symbols/config: `enum intel_uc_fw_status` encodes the state machine shown in the header comment; `enum intel_uc_fw_type` distinguishes GuC/HuC/GSC; `struct intel_uc_fw` carries selected/wanted file info, GEM object, GGTT mapping state, RSA metadata, DMA offset, and GSC-header flag; `INTEL_UC_RSVD_GGTT_PER_FW` statically reserves 2 MiB per firmware.
- Dependencies/integration: includes ABI header for `struct uc_css_header`, device info, GEM, and VMA types; inline helpers such as `intel_uc_fw_is_available()`/`intel_uc_fw_is_loaded()` are used by the `.c` implementation and likely wider uC code.
- Risks/study notes: status helpers BUG if called before early init; `status` is intentionally exposed as const through a union to discourage accidental writes; upload size excludes RSA/modulus/exponent and only covers CSS header plus uCode.
