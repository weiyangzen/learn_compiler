# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-member.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-member.cc`
Member-access and visibility fixture centered on class `A`, friend `get_values`, typedef `ATYPE`, namespace/anonymous enums, static members, and pointer-to-member `PMI`. `main` sets up `PMI pmi = &A::public_` and returns `a.*pmi + get_values(a)`, so the compiler must resolve public/protected/private/static/member-pointer cases correctly. Risks are access-control handling and anonymous-enum naming in debug info.
