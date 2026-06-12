# Research: sources/gcc/libatomic/config/loongarch/host-config.h

## Purpose
Defines LoongArch libatomic ifunc policy for 16-byte atomics, enabling runtime selection of wide atomic support when both LSX vector support and a matching CPU configuration bit are present.

## Important APIs/Data Structures
- `IFUNC_NCOND(N)` activates ifunc alternatives only for `N == 16`.
- `IFUNC_COND_1` checks `getauxval(AT_HWCAP)` for `HWCAP_LOONGARCH_LSX` and `__builtin_loongarch_cpucfg(2)` bit 30.
- When `IFUNC_ALT == 1`, the header enables `HAVE_ATOMIC_CAS_16`, `HAVE_ATOMIC_LDST_16`, `HAVE_ATOMIC_FETCH_ADD_16`, and `HAVE_ATOMIC_FETCH_OP_16`.

## Control Flow
All logic is preprocessor configuration except for the runtime expression inside `IFUNC_COND_1`. The file deliberately avoids trusting the ifunc resolver argument because of the referenced glibc bug, so runtime selection calls `getauxval` and `cpucfg` directly.

## Dependencies
- `<sys/auxv.h>` and Linux/glibc HWCAP reporting.
- `__builtin_loongarch_cpucfg`.
- Build conditions noted in the comment: GCC only defines the prerequisite sync/CAS macros for Linux+glibc configurations where ifunc support is valid.

## Integration Points
Generic 16-byte atomic sources consume these macros when generating LoongArch alternates. This header is purely a capability-selection layer; the actual 16-byte implementations live elsewhere in libatomic.

## Risks
The selection logic depends on both OS-reported HWCAP and a CPU configuration bit, so a mismatch between the two sources could produce surprising behavior. Because the file special-cases a glibc bug and bypasses resolver arguments, future ABI fixes may leave this code more conservative than necessary.

## Test/Build Signals
Expected signals include LoongArch Linux/glibc builds generating ifunc alternatives only for 16-byte atomics. Runtime tests should verify that wide atomics are enabled on LSX-capable systems and remain disabled on systems lacking either the auxv bit or the cpucfg capability bit.
