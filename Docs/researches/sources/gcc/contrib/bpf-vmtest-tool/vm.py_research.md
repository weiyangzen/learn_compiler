# Research: sources/gcc/contrib/bpf-vmtest-tool/vm.py

## Purpose
Provides the guest-execution layer for the BPF vmtest tool. It builds backend-specific VM launch commands, executes them, strips noisy boot logs, extracts BPF verifier logs, and exposes a simple `VirtualMachine` façade.

## Important APIs/data structures
- `VMConfig`: container for kernel image, rootfs path, guest command, and optional resource knobs.
- `bpf_verifier_logs(output)`: extracts text between loader log markers.
- `Vmtest`: backend implementation for an external `vmtest` command.
- `VMCommandResult`: normalized return object with `returncode`, `stdout`, `stderr`.
- `VirtualMachine`: user-facing wrapper with hypervisor registry.
- `BootFailedError`: distinguishes guest boot failures from command failures after boot.

## Control flow
`VirtualMachine` validates the requested hypervisor type and creates a backend-specific config wrapper. `execute()` delegates to the backend, currently only `Vmtest`.

Inside `Vmtest.run_command`, the backend builds a `vmtest` CLI with kernel and rootfs arguments. If the guest command is a compiled BPF loader binary, it rewrites the path to `/mnt/vmtest/<binary>` so the guest can access the mounted artifact. The subprocess is run with captured output and `cwd` set to the command’s parent directory. Successful runs return trimmed stdout after `_remove_boot_log`. On nonzero exit, the backend inspects stdout for the `===> Running command` marker: absence means boot failure and raises `BootFailedError`; presence means the VM booted and the guest command itself failed, so a `VMCommandResult` is returned instead.

## Dependencies
- Standard library: `logging`, `pathlib`, `subprocess`, `typing`.
- Local dependency: `KernelImage` from `kernel.py`.
- External dependency: an installed `vmtest` executable in `PATH`.

## Integration points
- Used by `main.py` to run either generated BPF loader binaries or arbitrary shell commands in a guest.
- `bpf_verifier_logs` is part of the CLI’s user-visible error-reporting path for verifier failures.
- Command-path rewriting assumes the `vmtest` backend mounts the host working directory at `/mnt/vmtest`.

## Risks
- Backend support is effectively single-implementation despite the registry abstraction.
- `cwd=Path(vm_config.command).parent` is awkward for plain commands like `uname -r`, where the “parent” is derived from a non-path string.
- Boot-success detection relies on a specific log marker in the `vmtest` tool’s stdout.
- `_boot_command` path rewriting only checks for `.bin` suffix, which is a narrow heuristic.

## Test/build signals
- CLI tests expect successful BPF runs to surface loader output and failed verifier runs to retain tagged verifier logs.
- `BootFailedError` vs `VMCommandResult` nonzero return is the main semantic distinction verified by callers.
- Presence of `===> Running command` in captured output is the backend’s internal boot-progress signal.
