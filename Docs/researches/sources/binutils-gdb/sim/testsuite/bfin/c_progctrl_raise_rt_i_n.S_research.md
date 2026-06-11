# Research: sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_raise_rt_i_n.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_raise_rt_i_n.S`
Operating-mode regression for `RAISE` events that return via both `RTN` and `RTI`. It is structurally close to `c_mode_supervisor.S`, but explicitly frames itself around “raise rtn/rti” behavior and uses the operating simulator environment. Study note: handler bodies are the same kind of state-stamping used by other mode tests, so compare this file against `c_mode_supervisor.S` if behavior seems redundant.
