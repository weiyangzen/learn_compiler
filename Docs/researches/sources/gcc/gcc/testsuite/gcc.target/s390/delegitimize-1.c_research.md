# Research: sources/gcc/gcc/testsuite/gcc.target/s390/delegitimize-1.c

## Purpose
This compile-only s390 test focuses on s390 address delegitimization in PIC/non-PIC lowering and
uses testsuite directives to verify backend behavior instead of program output. The source drives
the backend through helper routines such as skb_udp_tunnel_segment.

## Important APIs/Data Structures
Defined functions: skb_udp_tunnel_segment. Standalone declarations/prototypes:
skb_udp_tunnel_segment. File-scope state or declarations include int inner_ipproto, const int
*inet_offloads[42], *inet6_offloads[42], _Bool skb_udp_tunnel_segment_is_ipv6,
skb_udp_tunnel_segment_is_ipv6 ? inet6_offloads : inet_offloads.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points
skb_udp_tunnel_segment.

## Dependencies
Build-time gating comes from directives such as { dg-options "-m64 -fPIC -O2 -g -fdump-rtl-final-
details" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex. Volatile objects or inline asm are used to pin backend behavior, which increases
sensitivity to calling convention and register allocator changes.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-m64 -fPIC -O2 -g -fdump-rtl-final-
details" }; { dg-final { scan-rtl-dump-not "Failed to expand as dwarf:" "final" } }.
