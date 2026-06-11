# Research: sources/binutils-gdb/gdb/aarch32-linux-nat.c

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch32-linux-nat.c`
Purpose: helper routines for moving 32-bit ARM Linux native register state between kernel/native buffers and GDB’s `regcache`, used when debugging AArch32 tasks from AArch64 Linux support.

Important symbols/configuration:
- `aarch32_gp_regcache_supply` / `aarch32_gp_regcache_collect`: marshal general registers and CPSR/PC.
- `aarch32_vfp_regcache_supply` / `aarch32_vfp_regcache_collect`: marshal VFP `D` registers and `FPSCR`.
- `arm_apcs_32` controls whether status comes from `ARM_CPSR_GREGNUM` or the older PC-carried form.
- `gdbarch_addr_bits_remove` sanitizes the PC before storing it into the cache.
- CPSR reserved bits 20..23 are masked on supply and preserved on collect.

Dependencies: `regcache.h`, ARM register-number definitions from `arm-tdep.h` / `arm-linux-tdep.h`, and address cleanup helpers from `arch/arm-linux.h`.

Integration role: `aarch64-linux-nat.c` uses these routines when `bits_per_word == 32`, avoiding duplicated compat-mode register packing logic.

Risks:
- The helpers mutate the input `regs` buffer in place when masking CPSR and cleaning PC; callers must not assume the original buffer remains untouched.
- Correctness depends on exact kernel layout assumptions: GP regs indexed by ARM regnum and VFP `FPSCR` stored at `32 * 8`.
- `arm_apcs_32` mismatches would map status/control state incorrectly.

Study notes: this is a narrow ABI translation layer, not full target logic. The critical detail is “AArch64 host, AArch32 inferior” compat handling.
