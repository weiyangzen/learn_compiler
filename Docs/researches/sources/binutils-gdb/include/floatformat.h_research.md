# Research: sources/binutils-gdb/include/floatformat.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/floatformat.h`
Purpose: GDB’s abstract description of foreign floating-point encodings. Important symbols: `enum floatformat_byteorders`, `enum floatformat_intbit`, `struct floatformat` with bit positions/lengths, bias, NaN exponent, validator callback, and optional `split_half` for composite formats; many extern canonical format descriptors cover IEEE, VAX, x87-style extended, ARM mixed-endian, IA-64 spill, IBM long double, and bfloat16; conversion APIs `floatformat_to_double`, `floatformat_from_double`, `floatformat_is_valid`. Dependency is `ansidecl.h`; integration is with target register/memory decoding in GDB and any tool that must interpret non-host FP layouts. Risk: conversion to host `double` is inherently lossy for larger formats, and mixed-endian/split formats require careful bit numbering exactly as documented.
