# Research: sources/bpf-next/include/uapi/linux/lp.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/lp.h`
- Purpose: legacy parallel-printer UAPI: status bits, default timing constants, and printer ioctls.
- Important symbols: status flags `LP_*`, 8255 status bits `LP_P*`, defaults `LP_INIT_*`, ioctls such as `LPCHAR`, `LPTIME`, `LPRESET`, `LPGETSTATUS`, and the time64-sensitive `LPSETTIMEOUT`.
- Dependencies/configuration: depends on `__BITS_PER_LONG`, `time_t`, and `__kernel_long_t` to choose old vs new timeout ioctl encoding on 32-bit platforms.
- Integration role: lets userspace tune printer timeout/IRQ/abort behavior and query/reset the device.
- Risks: old ABI with compatibility complexity. `LPSETTIMEOUT` is a macro selecting between encodings based on userspace type sizes, so cross-abi tooling must be careful.
- Study notes: the compatibility switch for timeout is the interesting part; much of the rest is historical hardware control surface.
