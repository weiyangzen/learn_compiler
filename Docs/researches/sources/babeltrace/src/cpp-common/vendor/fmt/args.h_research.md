# Research: sources/babeltrace/src/cpp-common/vendor/fmt/args.h

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/args.h`
Purpose: implements fmt’s dynamic argument storage layer for runtime-built argument lists.

Important symbols/configuration: `detail::dynamic_arg_list` owns heap-stable nodes for copied arguments; `dynamic_format_arg_store<Context>` stores contiguous `basic_format_arg`s plus named-argument metadata, with `push_back`, `clear`, `reserve`, and implicit conversion to `basic_format_args<Context>`.

Dependencies: `format.h`/base fmt core types, STL `vector`, `memory`, `functional`.

Integration role: enables Babeltrace code to build fmt argument packs dynamically instead of using only compile-time variadics, which matters for logging and generic formatting paths.

Risks: copied values may allocate; named-argument handling inserts a sentinel-like metadata entry at `data_[0]`, so consumers depend on fmt’s internal layout contract. Stored references can outlive referents if callers misuse `std::reference_wrapper`.

Study notes: the design separates contiguous argument descriptors from non-relocatable owned payloads, which is the key lifetime/ABI trick in this file.
