# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-16.c

## Purpose
host order version (little endian). Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: be_ip6_addr, be_net_addr, main. Named aggregates struct _ip6_addr, struct _net_addr, struct _be_ip6_addr, struct _be_net_addr; typedefs int32_t, t_ip6_addr, t_net_addr, t_be_ip6_addr, t_be_net_addr. Key compiler/runtime entry points include __builtin_abort. Relevant file-scope state includes typedef __INT32_TYPE__ int32_t; typedef struct _ip6_addr t_ip6_addr; typedef struct _net_addr t_net_addr; typedef struct _be_ip6_addr t_be_ip6_addr.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 2 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target int32plus } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `run`. Key options: `-O3`. Target-support filters or skip/xfail rules are active for this case.
