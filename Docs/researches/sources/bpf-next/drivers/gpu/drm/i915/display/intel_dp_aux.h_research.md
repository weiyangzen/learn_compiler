# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux.h

Source group: `group-001657-9e116dc22533`
Grouped report: `Docs/researches/groups/group-001657-9e116dc22533_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux.h`

This header is the small public interface for the Intel AUX transport layer.

- Purpose:
  It declares AUX lifecycle (`intel_dp_aux_init()`, `intel_dp_aux_fini()`), AUX-channel selection (`intel_dp_aux_ch()`), the AUX interrupt wakeup hook (`intel_dp_aux_irq_handler()`), and two utility helpers (`intel_dp_aux_pack()`, `intel_dp_aux_fw_sync_len()`).
- Integration role:
  It is the contract consumed by DP initialization and IRQ code in the broader DP stack. The interface is intentionally narrow: register-level details stay private to `intel_dp_aux.c`, while callers only see setup/teardown, channel discovery, and a couple of reusable helpers.
- Risks and notes:
  The header assumes callers already manage the broader DP object lifecycle and platform state. Since it exposes only a thin API, most correctness constraints live in the `.c` implementation rather than here.
