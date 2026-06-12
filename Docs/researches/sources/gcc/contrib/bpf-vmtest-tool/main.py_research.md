# Research: sources/gcc/contrib/bpf-vmtest-tool/main.py

## Purpose
Command-line entry point for the GCC BPF vmtest tool. It validates configuration, defines the `kernel`, `bpf`, and `vmtest` subcommand tree, and coordinates kernel lookup/build, BPF compilation, and guest execution.

## Important APIs/data structures
- Command handlers: `cmd_kernel_list`, `cmd_kernel_remove`, `cmd_kernel_build`, `cmd_bpf_compile`, `cmd_vmtest`.
- Subcommand parser tree built with `argparse`.
- Dependencies on local modules: `bpf`, `kernel`, `vm`, `config`.
- `textwrap.indent` is used to present extracted verifier logs.

## Control flow
`main()` builds the top-level parser, configures logging, and requires `--vmtest-dir` or `VMTEST_DIR`. It validates that directory before calling `config.init_config`. Subparsers dispatch to one of three domains:

- `kernel list/remove/build` routes through `KernelManager`.
- `bpf compile` looks up a built kernel, compiles BPF source to bytecode, and optionally copies the object to the requested output path.
- `vmtest` resolves a kernel, prepares either a compiled BPF loader binary or an arbitrary command, boots the VM via `vm.VirtualMachine`, and translates the result into user-facing stdout plus exit status.

For BPF guest runs, success prints `BPF programs successfully loaded`; failures attempt to recognize loader verifier failures and emit extracted logs. The `__main__` wrapper catches `KeyboardInterrupt` and generic exceptions and turns them into logged errors with nonzero exit codes.

## Dependencies
- Standard library: `argparse`, `logging`, `pathlib`, `sys`, `textwrap`, `os`.
- Local modules: `bpf`, `kernel`, `vm`, `config`.
- Runtime requirement that `config.config` be initialized before lower layers use it.

## Integration points
- Front door for all other modules in `contrib/bpf-vmtest-tool`.
- Exposes the public UX that tests in `tests/test_cli.py` exercise.
- Bridges kernel artifacts from `kernel.py`, BPF build products from `bpf.py`, and guest execution from `vm.py`.

## Risks
- Several exception handlers collapse different failures into `sys.exit(1)`, which is simple for CLI use but loses structured error detail.
- `cmd_bpf_compile` marks `--output` as required even though its help text says it is optional.
- The CLI assumes an installed kernel matching the provided version string already exists for `bpf compile` and `vmtest`; no automatic build fallback is attempted.
- Output parsing for verifier failures depends on the loader string `Failed to load BPF skeleton`.

## Test/build signals
- `tests/test_cli.py` is the direct behavior contract for this module.
- Argument validation errors and missing `VMTEST_DIR` conditions are explicit startup signals.
- End-to-end success requires built kernels, functioning BPF toolchain components, and a working `vmtest` backend in PATH.
