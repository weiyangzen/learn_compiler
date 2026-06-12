# Research: sources/gcc/contrib/bpf-vmtest-tool/kernel.py

## Purpose
Implements kernel lifecycle management for the BPF vmtest tool: version/architecture naming, source download, extraction, configuration, compilation of kernel plus BPF tooling, artifact installation, cleanup, listing, and removal.

## Important APIs/data structures
- `KernelSpec` dataclass: immutable-looking identifier wrapper with derived paths for build dir, install dir, tarball, `bzImage`, `bpftool`, `libbpf.a`, and `vmlinux.h`.
- `KernelImage`: validated wrapper for an existing kernel image path.
- `KernelCompiler`: orchestration class with `_download_source`, `_extract_source`, `_configure_kernel`, `_compile_kernel`, `_copy_bzimage`, `_cleanup`, `compile_from_version`.
- `KernelManager`: user-facing operations `build_kernel`, `remove_kernel`, `list_kernels`, `get_kernel_from_version`.

## Control flow
`KernelManager.build_kernel` creates a `KernelSpec` and delegates to `KernelCompiler.compile_from_version`. That method short-circuits if the final `bzImage` already exists; otherwise it downloads the appropriate tarball, extracts it into a temporary build directory, concatenates config fragments into `.config`, runs `make olddefconfig`, builds `bzImage`, `bpftool`, and `libbpf`, copies resulting artifacts into a persistent kernel directory, and finally deletes both tarball and build tree.

Removal and lookup are lighter-weight: `remove_kernel` deletes the installed kernel directory, `get_kernel_from_version` resolves the canonical spec and returns both spec and `KernelImage`, and `list_kernels` scans the configured kernels directory for `linux-*` subdirectories. Download progress is reported through `_progress_hook`, which adapts behavior for TTY vs non-TTY stdout.

## Dependencies
- Standard library: `logging`, `os`, `shutil`, `subprocess`, `pathlib`, `re`, `sys`, `urllib`, `typing`, `dataclasses`.
- Local modules: `config`, `utils`.
- External tools: `tar`, `make`, `pahole`, kernel build system, internet access to `kernel.org`.

## Integration points
- Supplies `KernelSpec` and `KernelImage` objects to `bpf.py` and `vm.py`.
- CLI commands in `main.py` route kernel list/build/remove flows through `KernelManager`.
- Artifacts staged here (`bzImage`, `bpftool`, `libbpf.a`, `vmlinux.h`) are prerequisites for both BPF compilation and guest execution.

## Risks
- `_copy_bzimage` hard-codes `arch/x86/boot/bzImage`, so the broader `arch` abstraction is incomplete for non-x86 targets.
- Most failures terminate the process with `sys.exit(1)`, reducing composability as a library.
- Cleanup runs in a `finally` block, so debugging failed builds may require preserving artifacts manually.
- `friendly_cores = os.cpu_count() - 2` can become problematic on very small systems if `os.cpu_count()` returns `None` or a low value.

## Test/build signals
- Presence of an installed `linux-<version>-<arch>` directory containing `bzImage`, `bpftool`, `libbpf.a`, and `vmlinux.h` is the primary success signal.
- Log messages around `olddefconfig`, kernel build, `bpftool`, and `libbpf` identify the failing stage on errors.
- CLI tests indirectly depend on this module by resolving kernel versions before compiling or running BPF programs.
