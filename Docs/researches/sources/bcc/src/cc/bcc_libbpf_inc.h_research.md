# Research: sources/bcc/src/cc/bcc_libbpf_inc.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_libbpf_inc.h`
Single include switch for external vs vendored libbpf headers. If `HAVE_EXTERNAL_LIBBPF` is defined it includes `<bpf/...>` headers; otherwise it includes the bundled `libbpf/src/...` copies. Integration role is compile-time indirection that lets the same sources target either packaged or submodule libbpf. Risk is header/API skew between supported external libbpf versions and the vendored snapshot.
