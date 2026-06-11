# Research: sources/bpf-next/tools/testing/selftests/hid/Makefile

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/Makefile`
- Purpose: builds HID selftests, including host-side test binaries (`hid_bpf`, `hidraw`), BPF objects/skeletons from `progs/*.c`, and a local `bpftool`/`libbpf` toolchain.
- Important symbols/config: `TEST_PROGS`, `TEST_GEN_PROGS`, `VMLINUX_BTF_PATHS`, `BPF_CFLAGS`, `CLANG_BPF_BUILD_RULE`, `BPF_OBJS`, `BPF_SKELS`, and the host/target split for cross-compiles via `HOST_BUILD_DIR`/`HOST_BPFOBJ`. `OVERRIDE_TARGETS := 1` replaces default `lib.mk` rules.
- Integration/risk/study: integration is deep with kernel build infrastructure, BTF availability, libbpf, and bpftool-generated skeletons. Main risk is environmental brittleness: missing `vmlinux`, unsupported BPF toolchain, or mismatched host/target setup will fail the build before tests run.
