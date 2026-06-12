# Research: sources/gcc/libcc1/compiler.hh

## Purpose

This header defines the `cc1_plugin::compiler` abstraction used by `libcc1` to locate a compiler executable for plugin-driven compilation workflows. It provides a common interface for compiler discovery plus two concrete strategy classes that specialize how the compiler path is selected: one by matching a target-triplet regular expression and one by using an explicit driver filename.

Because this file is a header with declarations and trivial constructors only, it primarily documents the discovery contract rather than the search algorithm itself.

## Important APIs/data structures

### Namespace

- `cc1_plugin`
  Encapsulates compiler-discovery types for the plugin subsystem.

### Base class: `compiler`

- `explicit compiler(bool v)`
  Initializes the discovery object with a verbosity flag.
- `virtual ~compiler() = default`
  Makes the type polymorphic and safe to destroy via base pointers.
- `virtual char *find(const char *base, std::string &compiler) const`
  Core discovery API. The caller provides a compiler base name and an output string reference. The method returns `nullptr` on success or a malloc-allocated error string on failure, which implies the caller must eventually free the returned error text.
- `void set_verbose(bool v)`
  Mutates the runtime verbosity setting.
- `bool verbose`
  Protected state shared by subclasses for controlling diagnostic behavior.

### Derived class: `compiler_triplet_regexp`

- `std::string triplet_regexp_`
  Stores the triplet-selection pattern configured at construction time.
- `char *find(const char *base, std::string &compiler) const override`
  Overrides discovery to apply triplet-regexp-based selection.
- `compiler_triplet_regexp(bool v, const char *triplet_regexp)`
  Captures both verbosity and the matching expression.

### Derived class: `compiler_driver_filename`

- `std::string driver_filename_`
  Stores an explicit compiler driver path or filename.
- `char *find(const char *base, std::string &compiler) const override`
  Overrides discovery to resolve the compiler using the configured driver filename.
- `compiler_driver_filename(bool v, const char *driver_filename)`
  Captures both verbosity and the driver identifier.

## Control flow

At the interface level, the intended control flow is:

1. Client code constructs one of the `compiler` strategy objects with an initial verbosity mode.
2. The client optionally adjusts verbosity later via `set_verbose`.
3. The client invokes `find(base, compiler)`.
4. The active implementation populates the output `compiler` string with a resolved compiler path on success and returns `nullptr`.
5. On failure, the implementation returns an allocated error string instead of using exceptions.

Dynamic dispatch is central here: callers can work through the base `compiler` interface while selecting discovery behavior by instantiating a specific derived class. The header does not expose the actual search steps, filesystem probing, or regexp matching logic; those are deferred to out-of-line implementations.

## Dependencies

Directly visible dependencies are minimal:

- `std::string`
  Used for output parameters and stored configuration values.
- C-style string inputs (`const char *`)
  Used for the compiler base name and constructor parameters.
- Polymorphic inheritance and virtual dispatch
  Required for interchangeable discovery strategies.

There are also documented conceptual dependencies:

- `compiler-name.hh`
  Mentioned in the comment for `compiler::find` as the source of the compiler base-name convention.
- A malloc/free ownership convention
  The `find` comment states that failures return a "malloc'd error string", so callers and implementations must agree on allocation and release discipline.

The file itself does not include headers, so it relies on prior inclusion or transitive availability of `std::string` in the surrounding build context.

## Integration points

- `libcc1` plugin infrastructure
  The file comment identifies this as compiler handling for the plugin, so these classes are part of the compiler-launch/discovery layer used by the plugin runtime.
- Compiler-selection configuration
  The comments for the two derived classes reference external setters such as `set_triplet_regexp` and `set_driver_filename`, implying that higher-level configuration code chooses which concrete `compiler` implementation to install.
- Compiler invocation path resolution
  The `find` API writes the resolved path into an output string, making it a handoff point to later process-launch or driver-execution code.

## Risks

- Manual error-memory management
  Returning a malloc-allocated `char *` on failure is easy to misuse, especially in C++ code that otherwise uses RAII. Leaks or mismatched deallocation are plausible integration hazards.
- Header self-sufficiency
  This header uses `std::string` without showing an include for `<string>`. If not guaranteed elsewhere, include-order fragility can appear.
- Mixed string conventions
  The API mixes `const char *` inputs, `std::string` state, and `char *` error outputs, increasing conversion and ownership complexity.
- Hidden behavior behind virtual `find`
  Important behavior such as path lookup, regexp interpretation, and diagnostic emission is not visible here, so callers must rely on implementation correctness and consistent subclass semantics.
- Mutable verbosity
  `set_verbose` allows behavioral changes after construction. If shared across threads or reused across requests, this mutable state could produce inconsistent diagnostics unless externally synchronized.

## Test/build signals

Signals visible from this file alone are limited but still useful:

- The header guard `CC1_PLUGIN_COMPILER_HH` shows it is intended for repeated inclusion across translation units.
- Defaulted virtual destructor and straightforward constructors suggest low local implementation risk in this header itself.
- The lack of inline search logic means meaningful testing must occur in implementation files and at integration points that exercise `find`.
- A useful focused test surface would verify:
  successful population of the output `compiler` string,
  `nullptr` versus error-string return behavior,
  proper ownership/release of failure strings,
  and selection differences between the regexp-based and driver-filename-based strategies.

No direct build scripts, unit tests, or compile-time assertions are present in this source file, so there are no stronger build/test signals available from the assigned scope.
