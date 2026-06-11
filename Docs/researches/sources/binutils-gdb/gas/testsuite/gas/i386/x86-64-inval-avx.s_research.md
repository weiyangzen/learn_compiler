# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-avx.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-avx.s`
Purpose: rejects illegal 64-bit AVX conversion forms. Important items: `vcvtpd2dq`, `vcvtpd2ps`, `vcvttpd2dq` using memory source and only XMM destination in both syntaxes. Integration role: operand/form validation for AVX decoders. Risks/study notes: minimal file; the value is in ensuring GAS does not silently encode legacy-sized variants here.
