# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_sm.h

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_sm.h`
- Purpose: common ABI between the upper SI policy layer and low-level per-interface state machines.
- Important symbols: opaque `struct si_sm_data`; `enum si_sm_result` encodes scheduler decisions and terminal states; `struct si_sm_handlers` defines the state-machine vtable (`init_data`, `start_transaction`, `get_result`, `event`, `detect`, `cleanup`, `size`).
- Integration role: upper layers can bind any implementation that exports a `si_sm_handlers` instance; this header declares `kcs_smi_handlers`, `smic_smi_handlers`, and `bt_smi_handlers`.
- Dependencies: includes `ipmi_si.h` for shared SI types such as `struct si_sm_io`.
- Study notes: comments document exact contracts, especially error returns and timing semantics for `event()`. This file is the key interface boundary for SI extensibility.
