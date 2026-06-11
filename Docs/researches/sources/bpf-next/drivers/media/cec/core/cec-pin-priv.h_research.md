# Research: sources/bpf-next/drivers/media/cec/core/cec-pin-priv.h

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-pin-priv.h`
- Purpose: internal header for the software pin-level CEC implementation and error-injection support.
- Important symbols: pin op wrappers `call_pin_op`/`call_void_pin_op`, full `enum cec_pin_state`, error injection bitfield layout/constants, ring-buffer/event constants, and `struct cec_pin`.
- Dependencies/integration: builds on public `media/cec-pin.h`; consumed by `cec-pin.c` and `cec-pin-error-inj.c`; linked back to adapter state through `pin->adap`.
- Risks/study notes: `struct cec_pin` carries both timing-critical state machine variables and deferred-work accounting; understanding state transitions and packed error bitfields here is necessary before reading `cec-pin.c`.
