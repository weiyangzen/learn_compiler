# Research: sources/gcc/libgcc/config/i386/morestack.S

## Purpose
Implements x86 and x86-64 support routines for `-fsplit-stack`, including the main `__morestack` allocation path, the non-split fast path, and helper entry points for stack-guard management.

## Important APIs/Data Structures
- Primary entry points include `__morestack_non_split`, `__morestack`, `__morestack_large_model`, and stack-guard helpers.
- The code cooperates with external `__generic_morestack` and release helpers to switch stack segments.
- Constants such as `BACKOFF` and `NON_SPLIT_STACK` control how much extra space is requested.

## Control Flow
The non-split fast path checks whether enough current stack remains for a call into non-split code and, if so, rewrites the return path to avoid a full split. Otherwise control falls through into the main morestack path, which saves caller state, requests a new stack segment from the generic allocator, arranges continuation on the new stack, and later releases the old segment.

## Dependencies
Depends on the generic split-stack runtime, exact x86/x86-64 calling conventions, and target TLS/segment-register locations for stack guards.

## Integration Points
This file is entered directly from compiler-generated split-stack prologues and from linker-relaxed calls into non-split callees.

## Risks
Return-address rewriting, guard offsets, and varargs heuristics are all brittle and tightly coupled to compiler expectations.

## Test/Build Signals
Build signal is successful assembly for both 32-bit and 64-bit x86. Runtime signal is deep-recursion and mixed split/non-split-stack execution coverage.
