# Research: sources/gcc/libcc1/gdbctx.hh

## Purpose
This header implements the GDB-side base context used by both `libcc1` and `libcp1`. It owns compiler-launch configuration, RPC connection setup, vtable wiring for the public C interfaces, and the fork/exec sequence that runs GCC with the appropriate plugin attached.

## Important APIs/Data Structures
- Template `base_gdb_plugin<T>` where `T` is a public GCC front-end context struct.
- Internal subclass `local_connection : cc1_plugin::connection` forwards auxiliary output via the configured print callback.
- User-facing state: `print_function`, `args`, `source_file`, `verbose`, `plugin_name`, `fe_version`, `compiler_name`, `compilerp`.
- Vtable hooks:
  - `do_set_verbose`
  - `do_set_arguments`
  - `do_set_triplet_regexp`
  - `do_set_driver_filename`
  - `do_set_source_file`
  - `do_set_print_callback`
  - `do_compile`
  - `do_destroy`
- Template RPC forwarder: `rpc<CTX, R, const char *&NAME, Arg...>`.

## Control Flow
1. Construction initializes compiler-selection state and fills the exported base-context vtable with static adapter functions.
2. `do_set_arguments` resolves the actual compiler executable, prepends it to the argument list, and records user-supplied arguments.
3. `do_compile` creates a socketpair and stderr pipe, appends plugin arguments and output-path arguments, installs callbacks, and builds `argv`.
4. `fork_exec` forks; the child redirects stdout/stderr to the pipe and `execvp`s the compiler, while the parent performs the `'H'` version handshake and waits for incoming RPC queries.
5. The parent drains plugin requests through `wait_for_query`, then waits for child exit and reports overall success or failure.

## Dependencies
- Depends on `connection.hh`, `rpc.hh`, `compiler.hh`, and public GCC C/C++ context/vtable definitions included by consumers.
- Uses POSIX `socketpair`, `pipe`, `fork`, `dup2`, `execvp`, and `waitpid`.
- Relies on compiler-selection strategy objects such as `compiler_triplet_regexp` and `compiler_driver_filename`.

## Integration Points
- `libcc1.cc` and `libcp1.cc` derive their concrete context objects from this template.
- The plugin side expects the handshake and callback registration behavior defined here.
- User-visible libcc1/libcp1 entrypoints expose vtables populated by this header.

## Risks
- `args` is appended to during configuration and compile; repeated compile attempts on one context can accumulate arguments if the caller does not treat contexts as single-use.
- Child-process startup and RPC lifetime are tightly coupled; a launch failure or early plugin exit collapses the entire compile operation.
- The implementation assumes Unix process primitives and cannot serve non-POSIX environments directly.

## Test/Build Signals
- Strong build signal: this header underpins both C and C++ libcc1 front ends.
- Runtime signal: successful expression compilation requires correct vtable setup, handshake, and callback registration here.
- Verbose output routing and compiler auto-discovery behavior are observable through this layer during integration testing.
