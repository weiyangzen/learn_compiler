# Research: sources/gcc/contrib/bpf-vmtest-tool/config.py

## Purpose
Defines shared runtime configuration for the BPF vmtest tool. It centralizes filesystem layout, default compiler/tool flags, architecture-specific kernel config fragment paths, and environment-variable overrides.

## Important APIs/data structures
- `VMTestConfig` dataclass with fields for `vmtest_dir`, kernel tarball base URL, architecture, host/BPF compiler commands, and flag strings.
- Computed properties: `kconfig_rel_paths` and `kernels_dir`.
- `__post_init__` validation for existence and directory-ness of `vmtest_dir`.
- Module-global `config` singleton plus `init_config(vmtest_dir)` initializer.

## Control flow
On initialization, `VMTestConfig` captures defaults from the process environment and validates the target artifact directory. The `kconfig_rel_paths` property dynamically emits a fixed list of kernel selftest config fragments plus an architecture-specific fragment. `init_config` simply instantiates the dataclass and stores it in the module-global `config`.

## Dependencies
- Standard library: `platform`, `pathlib`, `os`, `dataclasses`.
- Environment variables such as `VMTEST_CC`, `VMTEST_CFLAGS`, `VMTEST_LDFLAGS`, `BPF_CC`, `BPF_CFLAGS`, and `BPF_INCLUDES`.

## Integration points
- Consumed by `bpf.py`, `kernel.py`, `main.py`, and tests as the shared mutable configuration state.
- `kernels_dir` determines where compiled kernels, `bpftool`, `libbpf.a`, and `vmlinux.h` are stored.
- Architecture-specific config paths influence the kernel build pipeline in `kernel.py`.

## Risks
- The module uses a mutable global singleton, so callers must initialize it before other modules rely on `config.config`.
- Flag values are stored as space-delimited strings, making later `.split(" ")` semantics sensitive to embedded whitespace.
- The default kernel tarball base URL is hard-coded.

## Test/build signals
- Initialization fails fast with `ValueError` if `vmtest_dir` is missing or not a directory.
- CLI startup in `main.py` validates this module before dispatching subcommands.
- Tests reset `config.config` between cases, which is an explicit signal that global state matters for isolation.
