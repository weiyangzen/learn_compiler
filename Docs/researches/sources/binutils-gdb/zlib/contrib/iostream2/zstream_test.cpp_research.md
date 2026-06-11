# Research: sources/binutils-gdb/zlib/contrib/iostream2/zstream_test.cpp

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/iostream2/zstream_test.cpp`
Purpose: minimal usage test for `zstream.h`, covering binary string serialization and formatted text output.

Important symbols/configuration:
- Writes `"This works well"`, stack buffer `h`, and string literal `g` using `ozstream::operator<`.
- Reads back via `read_string()` and `operator>` into heap/stack buffers.
- Reopens the same gzip file and writes formatted text with `setw`, `setfill`, `setprecision`.

Dependencies:
- `zstream.h`, `<math.h>`, `<stdlib.h>`, `<iomanip.h>`, and implicit `cout`/`endl` support from old iostream headers.

Integration role:
- Serves as an example and smoke test for the contrib iostream2 wrapper.

Risks:
- Uses `void main()`, which is non-standard.
- `char* g = "Goodbye";` is invalid in modern C++ because string literals are `const`.
- No assertions; correctness is manual via stdout or inspecting `temp.gz`.
- Depends on obsolete headers/APIs (`iomanip.h`, legacy iostream model).

Study notes:
- Confirms both binary length-prefixed string I/O and text-stream formatting paths exist in `ozstream`.
- Useful mainly as compatibility archaeology, not as a modern test.
