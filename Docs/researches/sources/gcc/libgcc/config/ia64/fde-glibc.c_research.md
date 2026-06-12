# Research: sources/gcc/libgcc/config/ia64/fde-glibc.c

## Purpose
Finds IA-64 unwind table entries at runtime on GNU/Linux by scanning loaded ELF program headers instead of relying on explicit register/deregister hooks at DSO load time.

## Important APIs/Data Structures
Defines `struct unw_ia64_callback_data`, `_Unwind_IteratePhdrCallback`, and `_Unwind_FindTableEntry`. The key data structures are `dl_phdr_info`, `Elf64_Phdr`, `Elf64_Dyn`, and `struct unw_table_entry`.

## Control Flow
The callback walks each object’s program headers, checks whether the target PC falls inside any PT_LOAD segment, records the PT_IA_64_UNWIND segment, and computes the object segment base. It then binary-searches the unwind table for the PC, records the matching entry, and derives the object GP from `DT_PLTGOT` for DSOs or from the live `gp` register for static executables.

## Dependencies
Depends on glibc `dl_iterate_phdr`, ELF program-header definitions from `<link.h>`, and IA-64 unwind table conventions from `unwind-ia64.h`.

## Integration Points
This file is the Linux-side provider of `_Unwind_FindTableEntry`, consumed by `unwind-ia64.c` whenever the IA-64 unwinder needs metadata for the current PC.

## Risks
It assumes PT_IA_64_UNWIND segments are present and unwind-table entries are sorted for binary search. Loader or toolchain changes that alter GP derivation or segment interpretation would break unwinding across DSOs.

## Test/Build Signals
Build signals include the explicit glibc version gate and absence of `inhibit_libc`. Runtime signals are successful exception handling and backtracing across static binaries and shared libraries.
