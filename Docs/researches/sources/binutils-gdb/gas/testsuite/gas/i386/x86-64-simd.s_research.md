# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-simd.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-simd.s`
Purpose: very broad positive SIMD/SSE/MMX corpus focused on memory forms and RIP-relative addressing. Important items: conversion ops, `movh*/movl*/movq`, shuffle/unpack, scalar FP arithmetic, PMOVSX/ZX, `insertps`, compare-with-immediate, and Intel syntax mirrors. Integration role: parser/encoder coverage for many legacy SIMD opcodes. Risks/study notes: long but readable if split into RIP-relative, scalar FP, PMOV*, and compare groups.
