# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dct_v1.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dct_v1.c`
- Purpose: reads one v1 DCT entry from MMIO and decodes identity fields.
- Core logic: reads four 32-bit words from `hci->DCT_regs + dct_idx * 16`, then reconstructs 48-bit PID plus DCR/BCR using `W1_MASK`/`W2_MASK`.
- Dependencies/integration: depends on `hci.h` bit macros and is used by `cmd_v1.c` after ENTDAA to identify the newly assigned device.
- Risks/study notes: no bounds checking on `dct_idx`; the PID reconstruction is compact and worth checking carefully when debugging endianness or spec-layout mismatches.
