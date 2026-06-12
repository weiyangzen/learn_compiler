# Research: sources/autoconf/build-aux/config.sub

## Purpose

`config.sub` validates and canonicalizes user-supplied system configuration names into GNU canonical triplets or quadruplets. It complements `config.guess`: `config.guess` detects a likely host string, while `config.sub` normalizes aliases and rejects invalid combinations.

## Important APIs/Data Structures

Its main data is the parsed configuration split into `field1` through `field4`, then reassembled through `basic_machine`, `basic_os`, `cpu`, `vendor`, `kernel`, `os`, and `obj`. The dominant “API” is the long series of ordered `case` statements that normalize aliases, infer missing vendors, validate CPU and OS names, and verify kernel/OS/object-format compatibility. `timestamp`, `usage`, and `version` provide metadata endpoints.

## Control Flow

The script handles `--help`, `--version`, and `--time-stamp`, with a special early escape for `*local*` machine types. It requires exactly one non-option argument. It splits the input on dashes, rejects more than four components, and interprets ambiguous two- and three-component forms by pattern-matching known OS families. Subsequent case blocks normalize machine aliases, vendors, kernels, and operating systems; validate recognized CPU, OS, and object-format values; and then enforce semantic combinations such as “libc-only names require an explicit kernel” or “`msvc` requires `windows`”. In the final stage, if the vendor is still `unknown`, it infers a better vendor from CPU/OS combinations, then prints the canonical string and exits successfully.

## Dependencies

`config.sub` depends only on standard shell utilities and no compiler, which is intentional because it is meant to validate arbitrary strings portably. Its knowledge base is embedded directly in the script as ordered case tables. It is usually shipped together with `config.guess`.

## Integration Points

Generated `configure` scripts use `config.sub` to sanitize `--build`, `--host`, and `--target` values. In this repository it is treated as imported infrastructure maintained via `build-aux/fetch.pl`. The script’s output format is the canonical contract expected by Autoconf macros and downstream toolchains.

## Risks

The script’s correctness depends on the completeness and ordering of its alias tables. A new CPU, kernel, or libc spelling can be rejected even if the actual platform is valid. Because it tries to infer omitted vendors and interpret ambiguous component counts, local edits can easily change accepted meanings for existing aliases. The explicit compatibility checks are conservative, so newer kernel/libc combinations may require upstream updates before they are accepted.

## Test/Build Signals

A successful run emits one canonical config string and exits 0; invalid inputs generate descriptive stderr messages naming the unrecognized CPU, OS, object format, or incompatible kernel/libc combination. The timestamp option is also useful in packaged builds to tell whether platform tables are recent enough. Consistency with `config.guess` is a practical integration signal because failed `configure` runs often involve the pair together.
