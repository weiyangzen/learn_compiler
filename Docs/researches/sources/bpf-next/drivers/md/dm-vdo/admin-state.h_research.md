# Research: sources/bpf-next/drivers/md/dm-vdo/admin-state.h

Source group: `group-002083-15edfacdf5e2`
Grouped report: `Docs/researches/groups/group-002083-15edfacdf5e2_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/admin-state.h`
Purpose: public definitions for VDO administrative states, their trait bits, and operation helper APIs.

Important symbols/configuration:
- `struct admin_state_code` defines the state taxonomy using flags rather than an enum.
- Extern pointers expose all named singleton states used across VDO.
- `struct admin_state` tracks current and next state, pending waiter completion, and initiator bookkeeping flags `starting`/`complete`.
- Inline helpers expose common predicates such as `vdo_is_state_normal()`, `...draining()`, `...loading()`, `...quiescent()`, `...resuming()`, and `vdo_is_state_clean_load()`.
- Declares the various start/finish APIs for load, resume, drain, and generic operations.

Dependencies:
- Includes `completion.h` and `types.h`.
- Consumed by `admin-state.c` and `action-manager.*`.

Integration role:
- Serves as the public state-machine contract for VDO subsystems.
- The inline predicates are intended to keep callers from peeking into raw state fields.

Risks:
- `current_state` is manipulated via `READ_ONCE`/`WRITE_ONCE`, but the rest of `struct admin_state` is not obviously protected here; callers need proper threading discipline from surrounding code.
- Because many helpers compare pointer identity against exported singleton objects, substituting dynamically allocated state descriptors would not work.

Study notes:
- The header shows the conceptual model clearly: state codes are descriptors with traits, while `admin_state` is mutable runtime state.
- Pair these declarations with `admin-state.c` to see which trait combinations actually matter for allowed transitions.
