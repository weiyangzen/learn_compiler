# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/interrupt_thread-1.c

## Purpose
This file checks the m68k `interrupt_thread` attribute for the FidoA CPU variant. It verifies that such a function ends with `sleep` instead of `rts` and performs no stack adjustment.

## Important APIs/Data Structures
Under `__mfido__`, the file declares and defines `foo` with `__attribute__((interrupt_thread))`, plus globals `a`, `b`, `c`, and `d` and external `bar`. The fallback `#else` branch emits raw `asm ("sleep")` so the test remains meaningful when the requested CPU option is overridden by the multilib configuration.

## Control Flow
In the real `__mfido__` path, `foo` saves four globals into locals, calls `bar`, and writes the saved values back, deliberately creating a nontrivial function body. In the fallback path there is no function body, only an assembly directive.

## Dependencies
The file depends on m68k FidoA target support and on testsuite assembly scanning. It is compiled with `-mcpu=fidoa -O2 -fomit-frame-pointer`.

## Integration Points
This test reaches attribute-specific epilogue generation and stack-usage rules for a specialized m68k subtarget. The conditional compilation around `__mfido__` also acknowledges multilib interaction with command-line CPU options.

## Risks
The test is architecture- and configuration-specific, so it may be opaque outside the FidoA context. Its strict scans for `sleep`, absence of `rts`, and absence of `sp` make it sensitive to backend implementation detail changes.

## Test/Build Signals
The file is compile-only. It passes when assembly contains one `sleep`, contains no `rts`, and contains no reference to `sp`.
