# Research: sources/bpf-next/include/trace/events/avc.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/avc.h`
- Purpose: single SELinux audit tracepoint for audited AVC decisions.
- Important symbols/configuration: `selinux_audited` records requested/denied/audited masks, result code, and source/target contexts plus target class as strings.
- Dependencies/integration: depends on `linux/tracepoint.h` and `struct selinux_audit_data` supplied by SELinux code. It is a narrow observability hook rather than a generic event class framework.
- Risks/study notes: trace payload includes security context strings, so it is sensitive from a diagnostics/privacy perspective. Straightforward header otherwise.
