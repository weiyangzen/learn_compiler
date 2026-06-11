# Research: sources/bpf-next/tools/net/ynl/tests/rt-link.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/rt-link.c`
- Purpose: tests `rt-link` dump plus create/delete/error-reporting for the `netkit` link kind.
- Important symbols: `rt_link_print()`, `netkit_create()`, `netkit_delete()`, generated setters for nested `linkinfo` and submessage-like `data.netkit.policy`, extack validation via `self->ys->err.msg`.
- Dependencies: `ynl.h`, `<arpa/inet.h>`, `<net/if.h>`, kselftest harness, generated `rt-link-user.h`.
- Integration role: exercises nested request building, notification-assisted create flow, nested reply parsing, and user-visible extack path formatting (`bad attribute: .linkinfo.data(netkit).policy`).
- Risks/study notes: `netkit_create()` depends on echo notifications to recover ifindex; if notifications are absent, it returns `0` and the test fails. The extack substring check is intentionally coupled to generator/runtime error-path wording.
