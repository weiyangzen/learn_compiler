# Research: sources/bpf-next/include/linux/kmsg_dump.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmsg_dump.h`
- Purpose: public interface for kernel log dumpers that extract printk history on panic/oops/shutdown-like events.
- Important symbols/config: `enum kmsg_dump_reason` orders dump triggers by priority; `struct kmsg_dump_iter` tracks log sequence bounds; `struct kmsg_dumper` registers a callback plus a maximum reason filter.
- Integration role: dump backends register with `kmsg_dump_register()` and consume logs through iterator helpers `kmsg_dump_get_line()`, `kmsg_dump_get_buffer()`, and `kmsg_dump_rewind()`. `kmsg_dump_desc()`/`kmsg_dump()` trigger fanout.
- Risks/study notes: `CONFIG_PRINTK` gates the real implementation; otherwise registration returns `-EINVAL` and dump accessors fail. The comment about `printk.always_kmsg_dump` matters for why later reasons may not dump by default.
