# Research: sources/bpf-next/net/core/skb_fault_injection.c

Source group: `group-004051-d8fbec717164`
Grouped report: `Docs/researches/groups/group-004051-d8fbec717164_research.md`

## `sources/bpf-next/net/core/skb_fault_injection.c`
Purpose: fault-injection hook for forcing skb head reallocation, with optional filtering by device name and debugfs/boot-parameter control.

Important symbols/configuration:
- Global state: `skb_realloc` with `fault_attr`, `devname`, and `filtered` flag.
- Decision point: `should_fail_net_realloc_skb()` checks optional device-name filter and generic fault-injection policy.
- Injection hook: `skb_might_realloc()` calls `pskb_expand_head(skb, 0, 0, GFP_ATOMIC)` when failure should be simulated.
- Boot param: `__setup("fail_skb_realloc=", fail_skb_realloc_setup)`.
- Debugfs: `fail_skb_realloc_debugfs()` creates fault-injection controls plus `devname` file.

Dependencies/integration:
- Built on the generic fault-injection framework and debugfs.
- Exported `skb_might_realloc()` is a lightweight call site hook for network code that wants to exercise reallocation-sensitive paths.
- `ALLOW_ERROR_INJECTION(should_fail_net_realloc_skb, TRUE)` marks the predicate for error-injection tooling.

Risks:
- `should_fail_net_realloc_skb()` dereferences `skb->dev`; callers must only use the hook when `skb->dev` is valid.
- `skb_might_realloc()` ignores `pskb_expand_head()` failure; the point is perturbation/testing, not guaranteed transformation.
- Device filtering is exact `strncmp(..., IFNAMSIZ)` after `strim()`, so subtle naming mismatches disable filtering silently.

Study notes:
- This file is small but ABI/tooling-relevant: boot arg name, debugfs node names, and exported symbol behavior are the public surface.
- Read it together with fault-injection users to see where forced head reallocation is meant to expose latent skb pointer/offset bugs.
