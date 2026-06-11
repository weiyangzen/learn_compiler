# Research: sources/bpf-next/drivers/sbus/char/oradax.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/oradax.c`
- Purpose: transport driver for Oracle’s Data Analytics Accelerator, exposing a character device that accepts CCB arrays or immediate commands, maps completion areas, pins user pages, and submits work to hypervisor DAX APIs.
- Important symbols/configuration: DAX opcode/address-type constants, CCB/CCA layouts (`struct dax_ccb`, `struct dax_cca`), per-open context `struct dax_ctx`, module param `dax_debug`, attach/detach routines, and file ops `open/read/write/mmap/release`.
- Core behavior: `dax_open()` allocates kernel CCB buffer and completion area; `dax_write()` distinguishes CCB execution from immediate `CCB_KILL/INFO/DEQUEUE`; `dax_ccb_exec()` copies user CCBs, validates fields, assigns real completion addresses, pins virtual-address pages, submits via `sun4v_ccb_submit()`, and reports partial acceptance.
- Dependencies: SPARC hypervisor interfaces (`sun4v_*`), machine description APIs, page-pinning MM APIs, char device core, and `<asm/oradax.h>` UAPI/contracts.
- Integration role: thin kernel mediation layer between userspace library code and hypervisor/coproc queueing semantics; most operation semantics live in user-provided CCB contents.
- Risks: strong single-thread ownership model (`owner` and `client`) with `-EUSERS` enforcement; page pinning/unpinning correctness is critical; CCB submission can be partial and relies on userspace to resubmit remainder; long CCBs consume two slots in preprocessing/locking loops.
- Study notes: completion area is user-mapped read-only, while actual CCB buffers stay kernel-private after copy-in; real address types are forbidden in user input and rewritten by the driver.
