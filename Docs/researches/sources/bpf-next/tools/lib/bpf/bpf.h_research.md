# Research: sources/bpf-next/tools/lib/bpf/bpf.h

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf.h`
- Purpose: public C API for low-level libbpf operations and option structs. It exposes the ABI surface implemented by `bpf.c`.
- Important symbols/configuration: almost every API uses an extensible `opts` struct beginning with `size_t sz` and ending at `...__last_field`, which is libbpf’s forward/backward compatibility contract. Key structs are `bpf_map_create_opts`, `bpf_prog_load_opts`, `bpf_btf_load_opts`, `bpf_link_create_opts`, `bpf_prog_query_opts`, `bpf_test_run_opts`, `bpf_get_fd_by_id_opts`, `bpf_token_create_opts`, and newer stream/struct_ops option structs. `BPF_LOG_BUF_SIZE` documents an important verifier-log sizing convention.
- Dependencies: `<linux/bpf.h>` for command enums and kernel structs; `libbpf_common.h`/`libbpf_legacy.h` for API/export machinery and compatibility.
- Integration role: callers build these structs, set `sz`, and pass them into `bpf.c`; comments document syscall semantics, especially in batch operations and info/query APIs where input/output buffers are mutated by the kernel.
- Risks: misuse of `sz`, stale zero-initialization, or invalid option combinations can silently disable newer fields or cause `-EINVAL`; some structs expose mutually exclusive fields (`attach_prog_fd`/`attach_btf_obj_fd`, relative FD vs ID patterns) that are only enforced at runtime.
- Study notes: this header encodes libbpf’s ABI evolution strategy. The `__last_field` macros and trailing zero-width bitfield idiom are worth understanding before touching any option struct. Comments around batch map APIs and info-query functions are especially important because kernel writes back counts/sizes.
