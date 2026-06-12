# Research: sources/gcc/contrib/bpf-vmtest-tool/bpf.py

## Purpose
Implements the BPF compilation side of the GCC `bpf-vmtest-tool`. It can compile eBPF C source to `.bpf.o`, generate a libbpf skeleton with `bpftool`, synthesize a small C loader, and compile that loader into a host executable used inside the VM test flow.

## Important APIs/data structures
- `generate_sanitized_name(path)`: converts source/object filenames into valid C identifier stems.
- `BPFProgram`: main orchestration class with class-scoped temporary base directory and per-program build artifacts.
- Key methods: `from_source`, `from_bpf_obj`, `compile_bpf`, `_compile_bpf`, `_generate_skeleton`, `_generate_loader`, `_compile_loader`.
- Artifact paths: `bpf_obj`, `bpf_skel`, `loader_src`, `output`.

## Control flow
Construction picks either a source path or existing bytecode path, derives a sanitized program name, and establishes a build directory under a shared temporary base directory. `from_source` compiles source to BPF bytecode and then builds the loader binary; `from_bpf_obj` skips straight to skeleton generation and loader compilation.

`_compile_bpf` assembles a compiler command using the global `config.config` object, kernel-specific include paths, and target-arch defines, then runs it through `utils.run_command`. `_generate_skeleton` shells out to `bpftool gen skeleton` and writes stdout into a header. `_generate_loader` writes a purpose-built C program that opens and loads the skeleton while dumping verifier logs. `_compile_loader` compiles that generated loader against `libbpf.a`, removing `GCC_EXEC_PREFIX` from the environment to avoid host compiler conflicts.

## Dependencies
- Standard library: `re`, `subprocess`, `logging`, `pathlib`, `sys`, `tempfile`, `typing`, `os`.
- Local modules: `utils`, `config`.
- External tools/libraries: BPF-target compiler, host C compiler, `bpftool`, `libbpf`, kernel-generated `vmlinux.h`.

## Integration points
- Called from CLI handlers in `main.py`.
- Requires `KernelSpec`-like objects from `kernel.py` to supply `vmlinux_path`, `bpftool_path`, and `libbpf_path`.
- Produces host binaries consumed by `vm.VirtualMachine` when running BPF validation in a guest.

## Risks
- Error handling is process-oriented: many failures log and `sys.exit(1)` rather than raising structured exceptions.
- Loader source is generated from string interpolation, so assumptions about program names and tool output are baked into generated C.
- The global temporary directory is class-scoped and persistent for the process lifetime, which can complicate cleanup expectations in long-lived sessions.
- Splitting config flags on literal spaces can mis-handle quoted arguments.

## Test/build signals
- Successful BPF compilation produces a `.bpf.o`, a skeleton header, generated loader source, and a final `.bin`.
- Verifier log markers embedded in the loader are later parsed by `vm.py` and asserted by CLI tests.
- Failures surface through subprocess exceptions, nonzero exits, or absent expected artifacts.
