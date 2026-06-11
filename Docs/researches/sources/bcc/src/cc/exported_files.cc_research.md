# Research: sources/bcc/src/cc/exported_files.cc

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/exported_files.cc`
Purpose: materializes embedded virtual headers/footers into static maps keyed by virtual include path. Important data are `ExportedFiles::headers_` and `ExportedFiles::footers_`, populated with raw-string contents from `compat/linux/virtual_bpf.h`, the exported BCC headers, and Clang’s `stdarg.h`. Dependencies are the included generated header fragments and `std::map<std::string, const char *>`. Integration role: `ClangLoader` remaps these paths into Clang’s preprocessor so BPF programs can `#include <bcc/...>` without filesystem copies. Risk: the virtual include set is fixed here; missing entries or stale embedded headers break compilation in ways that can be hard to diagnose.
