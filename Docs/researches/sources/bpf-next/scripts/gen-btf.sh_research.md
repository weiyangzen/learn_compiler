# Research: sources/bpf-next/scripts/gen-btf.sh

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gen-btf.sh`
- Purpose: wraps kernel BTF generation for one ELF target, handling the split between `vmlinux` output and module embedding. It drives `pahole`, `resolve_btfids`, and `objcopy`.
- Important flow: `--btf_base` switches mode to `module`; otherwise mode is `vmlinux`. `gen_btf_data()` emits detached BTF via `pahole` and post-processes it with `resolve_btfids`. `gen_btf_o()` builds `${ELF_FILE}.btf.o` containing only `.BTF`; `embed_btf_data()` injects `.BTF`, optional `.BTF.base`, and patches `.BTF_ids` into modules.
- Dependencies/config: uses many build env vars (`PAHOLE`, `RESOLVE_BTFIDS`, `CC`, `OBJCOPY`, `CLANG_FLAGS`, `KBUILD_*`, `objtree`). `is_enabled()` reads `${objtree}/include/config/auto.conf`; `KBUILD_VERBOSE` enables shell tracing.
- Integration role: produces `${1}.btf.o` and `${1}.BTF_ids` for `vmlinux`, or mutates a module ELF in place. The comment explicitly says `scripts/link-vmlinux.sh` consumes the `vmlinux` outputs.
- Risks/study notes: the `ET_REL` rewrite uses a raw `dd` patch at ELF header offset 16, so correctness depends on endianness detection and ELF layout assumptions. Cleanup behavior differs by mode. Failures in toolchain setup are fatal because of `set -e`.
