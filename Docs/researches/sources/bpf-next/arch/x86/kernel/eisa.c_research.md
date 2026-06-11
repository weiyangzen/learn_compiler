# Research: sources/bpf-next/arch/x86/kernel/eisa.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/eisa.c`
Performs a minimal EISA bus probe by checking the firmware signature in low memory. The main logic in `eisa_bus_probe()` skips Xen PV non-initial domains and SNP guests, `memremap`s `0x0FFFD9`, and sets global `EISA_bus` when it sees `"EISA"`. Dependencies are confidential-computing and Xen checks plus generic I/O memory mapping. Integration role is legacy bus presence detection during init; risk is low, with the only subtlety being skipped probing in environments where the physical signature is not trustworthy. Study note: this is a tiny compatibility shim, not active bus management.
