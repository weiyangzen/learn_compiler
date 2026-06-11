# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu2-defs.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu2-defs.h`
Purpose: register-address map for CIU2, the later Octeon interrupt unit.

Important symbols/configuration:
- Pure address macros for ACK, enable, raw/source, summary, and ready registers, mostly parameterized by `block_id` or `offset`.
- Separates IP2/IP3 domains and mailbox/workqueue/watchdog/RML sources.

Dependencies:
- Uses `CVMX_ADD_IO_SEG()` from the Octeon address helpers.

Integration role:
- Gives interrupt-controller code the MMIO constants for CIU2 hardware without embedding register-layout unions.

Risks:
- No typed field descriptions are present here; correctness depends on external code knowing each register’s semantics.
- Block indexing is large (`& 31`), so cross-core routing code must be careful.

Study notes:
- Compared with `cvmx-ciu-defs.h` and `cvmx-ciu3-defs.h`, this one is address-only and much thinner.
