# Research: sources/bpf-next/kernel/bpf/link_iter.c

Source group: `group-003903-8ea123d44cad`
Grouped report: `Docs/researches/groups/group-003903-8ea123d44cad_research.md`

## `sources/bpf-next/kernel/bpf/link_iter.c`

Purpose: implements the `bpf_link` iterator target so BPF iterator programs can enumerate live BPF links.

Important symbols/configuration:
- `struct bpf_iter_seq_link_info` stores the current numeric link ID cursor.
- `bpf_link_seq_start()/next()/stop()/show()` drive enumeration using `bpf_link_get_curr_or_next()` and release each link with `bpf_link_put()`.
- `struct bpf_iter__bpf_link` is the BPF-visible iterator context.
- Registration is through `bpf_link_reg_info`, `DEFINE_BPF_ITER_FUNC(bpf_link, ...)`, and `late_initcall(bpf_link_iter_init)`.

Dependencies:
- BPF link core for ID-based lookup and refcounting.
- Generic BPF iterator runtime and seq_file support.
- BTF ID typing for `struct bpf_link`.

Integration role:
- Provides a standardized iterator target over link objects, parallel to other BPF iterators.
- Uses `__bpf_link_seq_show(..., in_stop)` so iterator programs can observe an end-of-stream callback when `stop()` sees `v == NULL`.

Risks:
- Refcount discipline is central: each returned link is acquired by lookup and must be dropped either in `next()` or `stop()`.
- Iteration order is ID-based, so it reflects current link ID allocation rather than filesystem or attachment topology.

Study notes:
- This is a compact example of the generic iterator pattern: seq cursor state, typed context struct, show callback, target registration.
- The stop-path callback behavior is worth noting because not every iterator target emits a final null-context run.
