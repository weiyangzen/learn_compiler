# Research: sources/bpf-next/samples/bpf/Makefile

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/Makefile`
The central build script for BPF samples: declares user programs, kernel/BPF object dependencies, libbpf/bpftool bootstrap rules, LLVM/BTF probing, `vmlinux.h` generation, skeleton generation, and separate compile pipelines for modern `.bpf.c` objects versus older sample `.c -> LLVM IR -> llc` flows. Important configuration includes `CLANG`, `LLC`, `BPF_EXTRA_CFLAGS`, `VMLINUX_BTF{,_PATHS}`, architecture-specific flag handling, and the linked-skeleton flow for `xdp_router_ipv4`. Dependencies span Kbuild, libbpf, bpftool, LLVM toolchain, pahole, selftest helper objects, generated syscall headers, and host kernel headers. Risks are high build fragility and environment sensitivity: tool availability, header install state, BTF support, cross-compile target setup, and mixed legacy/modern BPF build styles all matter.
