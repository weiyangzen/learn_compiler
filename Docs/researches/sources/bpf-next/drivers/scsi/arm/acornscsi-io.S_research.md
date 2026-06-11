# Research: sources/bpf-next/drivers/scsi/arm/acornscsi-io.S

Source group: `group-003178-5ebd9203f8e5`
Grouped report: `Docs/researches/groups/group-003178-5ebd9203f8e5_research.md`

## `sources/bpf-next/drivers/scsi/arm/acornscsi-io.S`
ARM assembly fast-path for copying between Acorn SCSI card memory window and system memory. It implements two externally visible helpers: `__acornscsi_in` and `__acornscsi_out`.

Important symbols/configuration:
- `LOADREGS` abstracts APCS-32 vs APCS-26 return/load syntax.
- `__acornscsi_in` reads 16/8/4/2-byte chunks from device memory, repacking 16-bit-separated bytes into dense memory words.
- `__acornscsi_out` performs the inverse transformation for writes.
- `bic r0, r0, #3` aligns the MMIO start address down to a 4-byte boundary before block transfers.

Dependencies and integration role:
- Included by `acornscsi.c` data movement helpers `acornscsi_data_read` and `acornscsi_data_write`.
- Depends on ARM ABI details and platform headers (`asm/assembler.h`, `mach/hardware.h`).

Risks:
- ABI dependence (`__APCS_32__`/`__APCS_26__`) and hand-written register choreography make this fragile to refactoring.
- The routines assume a very specific device memory layout where bytes are effectively interleaved inside 32-bit words.
- No bounds checks here; correctness depends entirely on callers.

Study notes:
- Best read alongside `acornscsi_data_read`/`write` in `acornscsi.c`, which explain paging and why these helpers operate on shifted addresses.
