# Research: sources/bcc/libbpf-tools/btf_helpers.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/btf_helpers.c`
- Purpose/role: fallback machinery to supply a custom vmlinux BTF file when the host lacks native BTF, by unpacking an embedded tar.gz bundle.
- Key points: `ensure_core_btf()` checks `vmlinux_btf_exists()`, reads `/etc/os-release` + `uname`, inflates `_binary_min_core_btfs_tar_gz_*`, finds `./ID/VERSION/ARCH/KERNEL.btf` in a tar stream, writes it to a temp file, and sets `opts->btf_custom_path`; `cleanup_core_btf()` unlinks/frees it. Risks/study notes: temp-file and embedded-archive handling is brittle, and the visible code unconditionally calls `fclose(dst)` in cleanup, which is unsafe when `fdopen` never succeeded.
