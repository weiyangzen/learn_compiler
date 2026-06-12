# Research: sources/gcc/libgcc/config/aarch64/lse-init.c

## Purpose
This file initializes the hidden runtime gate `__aarch64_have_lse_atomics`, which determines whether out-of-line atomics should use Armv8.1 LSE instructions or LL/SC fallbacks.

## Important APIs/Data Structures
The key object is `_Bool __aarch64_have_lse_atomics` with hidden visibility. On GNU/Linux builds, a priority-90 constructor `init_have_lse_atomics` reads `AT_HWCAP` and checks `HWCAP_ATOMICS`.

## Control Flow
The constructor runs early, reads auxiliary vector hardware capabilities through `__getauxval`, and stores whether LSE atomics are available. Non-`__gnu_linux__` builds get the object definition without an initializer constructor.

## Dependencies
It depends on `auto-target.h` and on glibc-style `__getauxval` availability for Linux detection.

## Integration Points
The assembly implementations in `lse.S` branch on this symbol before choosing LSE instructions or fallback LL/SC loops.

## Risks
On non-Linux configurations selected into the build, the symbol remains default-initialized and callers must tolerate it staying false. Like the SME gate, constructor ordering matters if early runtime code wants LSE behavior immediately.

## Test/Build Signals
Build signals are the hidden boolean symbol and, on Linux, the constructor object code. Runtime signals are LSE paths activating on capable hardware and LL/SC fallback remaining active elsewhere.
