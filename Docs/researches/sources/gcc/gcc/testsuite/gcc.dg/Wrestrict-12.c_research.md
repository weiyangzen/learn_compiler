# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-12.c

## Purpose
PR tree-optimization/83456 - -Wrestrict false positive on a non-overlapping memcpy in an inline function This GCC C testsuite file targets the `Wrestrict-12.c` warning or diagnostic scenario. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `inline void pr83456_comment0 (void *d, void *s, unsigned N)`; `void call_pr83456_comment0 (void* src)`; `void pr83456_comment1 (unsigned n)`; `void ipip6_tunnel_clone_6rd (struct netdevice *dev, struct sit_net *sitn)`; `void sit_init_net (struct sit_net *sitn, struct netdevice *fb_tunnel_dev)`.
- External declarations: `extern void* memcpy (void*, const void*, __SIZE_TYPE__);`.
- Data structures: `struct netdevice { void *priv; };`; `struct ip_tunnel { struct netdevice *dev; int ip6rd[3]; };`; `struct sit_net { struct netdevice *fb_tunnel_dev; };`.
- Key globals or file-scope declarations: `char a[4];`.

## Control Flow
Top-level control flow is carried by `pr83456_comment0`, `call_pr83456_comment0`, `pr83456_comment1`, `ipip6_tunnel_clone_6rd`, `sit_init_net`. The interesting behavior is whether compilation remains warning-clean under the encoded flags. Relevant source constructs include if/else conditionals, for-loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- Success is signaled by clean compilation under the encoded warning mode with no explicit positive diagnostic markers.
