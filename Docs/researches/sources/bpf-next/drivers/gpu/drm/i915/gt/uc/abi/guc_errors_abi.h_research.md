# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_errors_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_errors_abi.h`
- Purpose/integration: Enumerates GuC response codes and boot/load-status codes for firmware bring-up and failure reporting.
- Key symbols/deps/risks: `enum intel_guc_response_status`, `enum intel_guc_load_status`, and `enum intel_bootrom_load_status` provide named decode values for status registers and protocol failures. Driver logging and diagnostics depend on these staying aligned with firmware.
