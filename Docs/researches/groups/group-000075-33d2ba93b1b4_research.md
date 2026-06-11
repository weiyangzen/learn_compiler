## `sources/bcc/src/lua/bcc/tracerpipe.lua`
Purpose: thin class wrapper around `trace_pipe` in tracefs for consuming kernel tracing output line-by-line and parsing standard ftrace fields.

Important symbols/configuration: `TracerPipe.TRACEFS` hardcodes `/sys/kernel/debug/tracing`; `TracerPipe.fields` is the Lua pattern used by `trace_fields()` to extract `task`, `pid`, `cpu`, `flags`, timestamp, and message. `open()` lazily opens `trace_pipe`, `readline()` delegates to `file:read()`, and `trace_fields()` loops until it finds a non-`CPU:` line matching the pattern.

Dependencies/integration: depends on a global `class()` helper and on `string.starts()` from `vendor/helpers.lua`. It is an integration point between Lua userland and Linux tracing/debugfs.

Risks: no explicit mode is passed to `read()`, so behavior depends on Lua file semantics; nonblocking support only checks `self.nonblocking` after `readline()` returns falsy, but `io.open()` itself is not configured nonblocking here. Parsing is pattern-fragile against kernel trace format changes.

Study notes: the `"CPU:"` skip suggests it expects `trace_pipe` banner/noise lines intermixed with normal records. This file is intentionally minimal and leaves file descriptor mode/control to surrounding code.

## `sources/bcc/src/lua/bcc/usdt.lua`
Purpose: Lua wrapper for libbcc USDT context creation, probe enabling, argument text generation, and uprobe attachment discovery.

Important symbols/configuration: `Usdt.static.open_contexts` tracks live objects for `cleanup()`. `initialize(args)` accepts either `pid` or `path`, builds a `bcc_usdt_*` context, and asserts success. `enable_probe()` maps probe names to BPF function names. `_get_text()` calls `bcc_usdt_genargs`; `_attach_uprobes()` collects libbcc callback results and calls `bpf:attach_uprobe(args)` per discovered site.

Dependencies/integration: depends on LuaJIT `ffi`, `bcc.libbcc`, and a global `class()` implementation. It bridges high-level Lua tracing setup to libbcc’s C-side USDT discovery.

Risks: lifecycle is manual; `_cleanup()` clears `self.context` but `open_contexts` is never pruned. Callback results are buffered in Lua before attach, which is simple but may allocate more than necessary for large probe sets.

Study notes: callback marshaling preserves `binpath`, `fn_name`, `addr`, and `pid`, so the downstream BPF object must accept those exact keys. `cleanup()` is a process-level sweep rather than object-finalizer-based cleanup.

## `sources/bcc/src/lua/bcc/vendor/argparse.lua`
Purpose: bundled pure-Lua argument parser with a DSL for parsers, commands, options, flags, mutex groups, usage/help generation, and error-tolerant parsing.

Important symbols/configuration: custom `class()` builds `Parser`, `Command`, `Argument`, `Option`, `ElementState`, and `ParseState`. Properties such as `args`, `count`, `default`, `action`, `convert`, `target`, and `defmode` drive runtime behavior. Built-in actions include `store_true`, `store_false`, `store`, `count`, `append`, and `concat`. `Parser:parse()` exits on error; `Parser:pparse()` returns `(ok, result_or_err)`.

Dependencies/integration: standalone vendored module; only uses Lua stdlib/debug. It is a general CLI/config layer likely used by Lua tools in this subtree.

Risks: large stateful parser with many corner cases around defaults, repeated invocations, and varargs. Help/action callbacks call `os.exit`, so embedding contexts must opt into `pparse()` if they need recoverable errors. Suggestion logic (`get_tip`) is edit-distance-lite and string-only.

Study notes: the file mixes declarative parser construction with imperative parse state machines; `ElementState` is the core abstraction to study first. Mutex handling is explicit and enforced at option invocation time, not after full parse.

## `sources/bcc/src/lua/bcc/vendor/helpers.lua`
Purpose: global helper/bootstrap module that patches standard libraries, adds utility functions, installs strict global access, and exposes logging/class helpers.

Important symbols/configuration: overrides `string.format` to support `%p` for `uint64_t` FFI pointers; adds `string.starts`, `lstrip`, `ends`, `escape`, `split`; table helpers (`count`, `bsearch`, `join`, `build`, `values`, `tuples`); `os.exists`, `os.spawn`; colored `log.info`; strict `_G` metatable; `rawset(_G, "class", require("bcc.vendor.middleclass"))`.

Dependencies/integration: depends on LuaJIT `ffi`, debug APIs, and bundled `middleclass`. This file is foundational: later code assumes `class`, string extensions, and strict globals exist.

Risks: monkey-patching `string.format`, `_G`, and string metatable changes runtime semantics globally. `table.tuples` appears buggy: it references `t` instead of parameter `T`, so iteration would fail. `os.spawn` shells arbitrary formatted strings, which is simple but injection-prone.

Study notes: colon-call usage like `line:starts("CPU:")` relies on these string helpers. Strict-global enforcement is useful for catching typos but makes module load order important.

## `sources/bcc/src/lua/bcc/vendor/json.lua`
Purpose: compact pure-Lua JSON encoder/decoder.

Important symbols/configuration: `json.stringify()` distinguishes arrays vs objects via `kind_of`; `json.parse()` recursively parses objects, arrays, strings, numbers, booleans, and `null`. `json.null` is a sentinel table preserving JSON nulls in parsed structures.

Dependencies/integration: no external dependencies; fully self-contained vendored utility. Suitable for embedding in tools without C JSON bindings.

Risks: parser explicitly does not handle `\u` Unicode escape decoding. `parse_str_val` is recursive per character, which is simple but can be expensive or stack-heavy for very long strings. Object key ordering on stringify follows Lua `pairs`, so output is nondeterministic.

Study notes: empty tables serialize as objects, not arrays. Number parsing is permissive but delegates final validity to `tonumber`.

## `sources/bcc/src/lua/bcc/vendor/middleclass.lua`
Purpose: vendored object system implementing classes, inheritance, mixins, class/static methods, instance allocation, and `isInstanceOf`/`isSubclassOf`.

Important symbols/configuration: `middleclass.class(name, super)` is the main entry point. Internals revolve around `__instanceDict`, `__declaredMethods`, subclass propagation, and `_createIndexWrapper` for preserving inherited `__index` behavior. Default mixin provides `allocate`, `new`, `subclass`, and `include`.

Dependencies/integration: standalone; used via global `class` set by `helpers.lua`. Many Lua files in this subset rely on its `ClassName = class("Name")` pattern.

Risks: metatable-heavy design means debugging method lookup can be nontrivial. Because declared methods propagate to subclasses unless overridden, runtime method replacement affects descendants.

Study notes: `static` is a separate table, but the class object’s metatable exposes it transparently. Understanding `__call` on class objects explains why `Class(...)` invokes `initialize`.

## `sources/bcc/src/lua/bcc/vendor/posix.lua`
Purpose: small LuaJIT FFI wrapper for selected POSIX/Linux timing and CPU-count functions.

Important symbols/configuration: defines `CLOCK` constants; exports `time_ns(clock)`, `sleep(seconds, clock)`, `cpu_count()`, and `tonumber64(n, base)`. It conditionally avoids redeclaring `clock_*` functions if `syscall` is already present.

Dependencies/integration: uses LuaJIT `ffi`; optional coexistence with `syscall`. Serves as low-level OS utility glue for other Lua code.

Risks: `sleep()` appears incorrect: `math.modf(seconds)` returns a fractional part in seconds, but `tv_nsec` is assigned `ns / 1e9` instead of `ns * 1e9`. `tonumber64()` returns cdata from `strtoull`, not a Lua number.

Study notes: `time_ns()` defaults to `CLOCK.MONOTONIC_RAW`, which is appropriate for interval measurement. This module is intentionally narrow and Linux-specific.

## `sources/bcc/src/lua/bpf/bpf.lua`
Purpose: core LuaJIT-to-eBPF compiler/runtime bridge, plus map, socket, tracepoint, kprobe, uprobe, and tracelog helpers.

Important symbols/configuration: `create_emitter()` builds the single-pass code generator state (`V`, `code`, `Vstate`) and implements register allocation, spilling, constant folding, loads/stores, comparisons, helper calls, map operations, and bytecode opcode handlers in `BC`. `compile(prog, params)` decodes LuaJIT bytecode and feeds opcodes into the emitter. Runtime helpers include `map()`, `socket()`, `tracepoint()`, `kprobe()`, `uprobe()`, `tracelog()`, and disassembly helpers `dump()`/`dump_string()`.

Dependencies/integration: depends heavily on `ffi`, `bit`, `syscall`, `bpf.ljbytecode`, `bpf.cdef`, `bpf.proto`, and `bpf.builtins`; loads `bpf.elf` dynamically for uprobes. This is the integration hub for compilation and kernel attachment.

Risks: many explicit `NYI` branches show partial opcode/type coverage. The compiler is stateful and verifier-sensitive; bugs in null-guard tracking, shadow copies, or spill/fill compensation can yield invalid eBPF. Several code paths rely on kernel/libsyscall behavior and exact structure layouts.

Study notes: start with `compile()`, then `create_emitter()`, then `BC` opcode handlers. The emitted code model tracks both compile-time constants and runtime storage, which is the main design idea. Specs in `spec/codegen_spec.lua` document expected output patterns better than prose.

## `sources/bcc/src/lua/bpf/builtins.lua`
Purpose: maps selected Lua/FFI/library functions to eBPF instruction sequences or helper calls.

Important symbols/configuration: `builtins` maps bit ops to ALU mnemonics and implements compiler intrinsics for `ntoh`/`hton`, `xadd`, `probe_read`, `ffi.cast`, `ffi.new`, `ffi.copy`, `print` (`trace_printk`), perf submission, stack ID lookup, skb byte loads, `comm`, math log helpers, and helper-call wrappers (`cpu`, `rand`, `time`, `pid_tgid`, `uid_gid`). `width_type()` and `sizeofattr()` support type reflection.

Dependencies/integration: used by `bpf.lua` during CALL lowering. Depends on LuaJIT `ffi`, `bit`, and `bpf.cdef`.

Risks: many builtins assume specific pointer provenance (`ptr_to_probe`, stack-backed buffers, map-backed pointers). Several branches are intentionally unsupported and throw `NYI`. The custom `print` semantics differ from normal Lua `print`, which can surprise readers.

Study notes: this file effectively defines the language surface area of compilable Lua. If a Lua function call compiles successfully, it is usually because it is recognized here or reduced earlier into an ALU operation.

## `sources/bcc/src/lua/bpf/cdef.lua`
Purpose: central FFI declaration and compatibility layer for eBPF constants, helper IDs, syscall enum gaps, stacktrace metatype support, and runtime reflection helpers.

Important symbols/configuration: declares `struct bpf`, `struct bpf_cmd`, `struct bpf_func_id`, and `struct bpf_stacktrace`. Validates `syscall` BPF support and backfills `S.c.BPF_MAP` / `S.c.BPF_PROG` enums for older ljsyscall versions. Exports helpers `typename`, `isptr`, `isimmconst`, `osversion`, `event_reader`, and `tracepoint_type`.

Dependencies/integration: depends on `ffi`, `bit`, and `syscall`. It is the ABI/constants source for the compiler and runtime helpers.

Risks: hard-fails if ljsyscall lacks BPF syscall support. `tracepoint_type()` parses kernel `format` files into ad hoc FFI struct strings, which is pragmatic but format-dependent.

Study notes: `event_reader()` wraps perf sample frames and optionally casts payloads to a user-supplied FFI type. `isimmconst()` is central to constant-folding decisions in the compiler.

## `sources/bcc/src/lua/bpf/elf.lua`
Purpose: minimal libelf-based ELF reader for resolving load addresses and symbol offsets, mainly for uprobe symbol translation.

Important symbols/configuration: FFI declares libelf/GElf types and APIs; `M.open(path)` returns a `struct Elf_object` with methods `close()`, `loadaddr()`, and `resolve(name, pattern)`. Optional C++ demangling is controlled by `CPP_DEMANGLER` or auto-discovery of `c++filt` on `PATH`.

Dependencies/integration: depends on `syscall`, `ffi`, and system `libelf`. Used by `bpf.lua`’s `uprobe()` to turn `object:symbol` into file+offset.

Risks: symbol resolution walks both `SYMTAB` and `DYNSYM` linearly, so large objects may be slow. Demangling shells out via `io.popen`, which is operationally convenient but external-process-dependent.

Study notes: `resolve(k, pattern)` can exact-match or `string.match` depending on `pattern`. `loadaddr()` returns the first `PT_LOAD` segment virtual address, which is then subtracted from symbol value for uprobe offsets.

## `sources/bcc/src/lua/bpf/init.lua`
Purpose: package entrypoint shim.

Important symbols/configuration: `return require('bpf.bpf')`.

Dependencies/integration: makes `require('bpf')` load the main compiler/runtime module.

Risks: none visible beyond whatever `bpf.bpf` does.

Study notes: this indirection is what the specs use when they `require('bpf')`.

## `sources/bcc/src/lua/bpf/ljbytecode.lua`
Purpose: LuaJIT bytecode decoder adapter used by the compiler.

Important symbols/configuration: `decode_ins(func, pc)` reads `jit.util.funcbc`, interprets mode bits, resolves jump targets/constants/upvalues, and converts opcode numbers to mnemonic strings via `jit.vmdef.bcnames`. Exports `decoder(func)`, `dump(func)`, and `funcinfo(...)`.

Dependencies/integration: depends on `jit.util`, `jit.vmdef`, and `bit`. It is the front-end from LuaJIT bytecode into `bpf.lua`’s opcode dispatch.

Risks: explicitly targets LuaJIT 2.0 bytecode conventions; version drift could break mode decoding. It assumes valid function objects and lets underlying APIs throw on bad input.

Study notes: this module does not optimize; it only exposes portable bytecode structure. The compiler’s opcode table keys (`ADDVN`, `TGETS`, etc.) come directly from here.

## `sources/bcc/src/lua/bpf/proto.lua`
Purpose: protocol/type description layer for packet structs, `pt_regs`, dissector chaining, and named protocol constants used by the compiler.

Important symbols/configuration: FFI declares `sk_buff`, ethernet/IP/TCP/UDP/etc. structs, plus arch-specific `pt_regs` mapping for `x64`. `M.type()` creates typed dissector descriptors with `source` metadata. Metatypes implement chained access like `eth.ip.udp.data`, using helpers `next_offset`, `next_skip`, and `skip_eth`. `M.c` exports ethertype/IP constants.

Dependencies/integration: depends on `ffi` and `syscall`. Used by `bpf.lua` to seed the compile environment (`pkt`, `eth`, `proto.*`) and by builtins/load logic to know pointer provenance.

Risks: structure layouts are hand-declared and architecture-sensitive. `pt_regs` support is effectively x64-only here; non-x64 falls back to an empty struct.

Study notes: the important concept is that dissector objects carry both C type and effective packet offset/source metadata. Accessing a field may mean “load now” or “advance parser offset” depending on metatype method.

## `sources/bcc/src/lua/bpf/spec/codegen_spec.lua`
Purpose: primary compiler regression suite asserting emitted eBPF assembly strings for many language/compiler features.

Important symbols/configuration: `normalize_code()` canonicalizes whitespace for comparisons. `compile(t)` compiles via `require('bpf')` and compares `bpf.dump_string(code, 1, true)` against `t.expect`. `makemap()` builds mock map descriptors with fd `42`.

Dependencies/integration: depends on `ffi`, `syscall`, and the `bpf` package; intended for a Busted-style test runner. It exercises constants, variable handling, packet access, stack memory, maps, and control flow.

Risks: expected output strings encode current codegen shape very tightly, so harmless instruction reshuffling will break tests. Comments note several known non-optimized cases (`NYI`, dead stores, zero-fill).

Study notes: this file is the best executable specification for compiler behavior. The test corpus also documents intended semantics for NULL checks, map access lowering, and dissector addressing.

## `sources/bcc/src/lua/bpf/spec/compile_spec.lua`
Purpose: smoke test that a simple BPF program using a mock map and `xadd` compiles successfully.

Important symbols/configuration: creates a mock map table with `__map = true`, compiles a small function referencing `pkt.ip.proto`, and asserts returned code table plus exact `pc == 15`.

Dependencies/integration: depends on `ffi` and package `bpf`. It checks integration across environment seeding, protocol access, builtins, and basic code generation.

Risks: exact PC count is brittle against legitimate backend changes. The mock map is minimal and does not test kernel-side load/attach behavior.

Study notes: useful as a quick “can the compiler pipeline initialize at all?” test.

## `sources/bcc/src/lua/bpf/spec/decoder_spec.lua`
Purpose: tests the LuaJIT bytecode decoder wrapper.

Important symbols/configuration: uses a simple function `f = function (x) return x + 1 end`, verifies the first decoded opcode is `ADDVN`, spies on `jit.util.funcbc`, asserts errors on bad input, and calls `bytecode.dump(f)`.

Dependencies/integration: depends on `bpf.ljbytecode` and `jit.util`; assumes a spy-capable test framework.

Risks: opcode expectation is LuaJIT-version-sensitive. Bad-input cases rely on underlying decoder errors rather than custom validation.

Study notes: this is a narrow unit test for the frontend decoder, not the compiler itself.

## `sources/bcc/src/lua/bpf/spec/elf_spec.lua`
Purpose: optional test coverage for ELF symbol resolution.

Important symbols/configuration: `pcall(require, 'bpf.elf')` skips the suite if libelf support is unavailable. Tests opening `/bin/sh`, resolving `loadaddr()`, finding `malloc`, and handling nonexistent inputs.

Dependencies/integration: depends on system ELF/libelf availability and on `/bin/sh` containing a resolvable `malloc` symbol path via linked object metadata.

Risks: environment-sensitive and potentially flaky across distros or stripped binaries. The skip-on-require-failure pattern avoids hard failures when libelf is absent.

Study notes: this is pragmatic integration testing rather than hermetic unit testing.

## `sources/bcc/src/lua/bpf/spec/helper.lua`
Purpose: test bootstrap/shim file that defines FFI `struct bpf_insn` and injects a mock `syscall` module into `package.loaded`.

Important symbols/configuration: mocked `syscall` exposes `bpf`, minimal `c.BPF_MAP`/`c.BPF_PROG`, and `abi.arch = 'x64'`. Mocked `syscall.helpers.strflag` returns a lookup/callable flag table compatible with the production code.

Dependencies/integration: intended to be loaded before specs so compiler modules can require `syscall` without a real ljsyscall/BPF syscall backend.

Risks: only mocks the subset needed by tests; production-only code paths may remain untested. Architecture is fixed to x64 for tests.

Study notes: this file explains why spec files can run in environments without kernel BPF support.

## `sources/bcc/src/lua/src/main.c`
Purpose: standalone `bcc-lua` interpreter entrypoint that opens Lua, loads the `bcc` library, installs CLI globals, and executes the main chunk with traceback/error handling.

Important symbols/configuration: `docall()` wraps `lua_pcall` with a `traceback` function and SIGINT hook (`laction`/`lstop`). `pmain()` opens standard Lua libs, requires `"bcc"`, sets global `BCC_STANDALONE`, populates global `arg`, and calls the top-level chunk. `main()` requires `geteuid() == 0` and exits early otherwise.

Dependencies/integration: depends on Lua C API headers/libraries and a loadable `bcc` Lua module. This is the binary launcher for the Lua side of BCC.

Risks: root requirement is hardcoded, which simplifies privileged operations but blocks unprivileged use cases. `pmain()` calls `docall(L, 0, 1)` without obviously pushing a script/chunk in this file, so actual execution depends on how/where the initial chunk is placed by surrounding build/runtime logic.

Study notes: error reporting mirrors the stock Lua interpreter structure. Signal handling is cooperative via Lua hooks, not async-safe interruption of arbitrary C code.

## `sources/bcc/src/lua/src/squish.lua`
Purpose: Lua script packer/bundler that reads a `squishy` manifest, resolves modules/resources/main files, and writes a single squashed output file.

Important symbols/configuration: parses short/long CLI options into `opts`; defines manifest DSL functions like `Module`, `Resource`, `AutoFetchURL`, `Main`, `Output`, `Option`, and `GetOption`. Resolves Lua modules using `package.path`/`package.cpath`, optionally fetches missing modules over HTTP, packs them into `package.preload`, optionally embeds resources/virtual IO, and appends main files.

Dependencies/integration: depends on filesystem IO, optional `socket.http`, and a `squishy` config file in `base_path`. This is build tooling, not runtime tracing logic.

Risks: extensive use of globals and direct `print` rebinding makes control flow loose. Module fetching over HTTP is opt-in but still security-sensitive. Resource embedding uses quoted string literals rather than long brackets, which is simpler but can inflate escaping overhead.

Study notes: the generated bundle can override `io.open`, `io.lines`, `dofile`, and `loadfile` when `virtual_io` is enabled. This script is effectively a custom packager for Lua distribution.

## `sources/bcc/src/python/CMakeLists.txt`
Purpose: CMake logic for staging Python sources, generating templated `.py` files, building source distributions, and installing Python bindings for one or more Python commands.

Important symbols/configuration: defaults `PYTHON_CMD` to `python3`; appends Debian `--install-layout deb` unless disabled; copies `.py` files and configures `.py.in` templates into per-interpreter build dirs. For each interpreter, it creates an `sdist` target `bcc_py_<escaped-cmd>` and installs via `setup.py install ... --record`.

Dependencies/integration: depends on `setup.py`, `REVISION`, `CMAKE_INSTALL_PREFIX`, and optionally `PYTHON_PREFIX`/`PY_SKIP_DEB_LAYOUT`. It is the Python packaging/build bridge for the repo.

Risks: relies on legacy `setup.py sdist/install` flows rather than modern PEP 517 tooling. `foreach(PY_CMD ${PYTHON_CMD})` means multi-interpreter handling depends on how `PYTHON_CMD` is passed and tokenized by CMake.

Study notes: the build process is staging-based: source files are first mirrored into `${CMAKE_CURRENT_BINARY_DIR}/bcc-<python>`, then packaging/installation runs from that generated tree.
