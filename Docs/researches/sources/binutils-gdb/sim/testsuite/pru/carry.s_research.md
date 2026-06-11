# Research: sources/binutils-gdb/sim/testsuite/pru/carry.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/carry.s`
Purpose: exhaustive PRU ALU carry/borrow regression for `add`/`adc`, `sub`/`suc`, `rsb`/`rsc` across 32/16/8-bit destination and source subregister modes. Key symbols are macros `test1` and `test_seq`, which preload registers, chain flag-dependent ops, and compare against exact expected results; it depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc) for `start/pass/fail`. Integration role is simulator semantic coverage for carry propagation, especially mixed-width and consecutive-instruction cases; risk is that flag behavior is only observed indirectly through result values, so a simulator could still mishandle hidden status state not exposed by these sequences.
