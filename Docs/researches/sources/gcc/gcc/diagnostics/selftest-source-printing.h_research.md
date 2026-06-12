# Research: sources/gcc/gcc/diagnostics/selftest-source-printing.h

## Purpose
`selftest-source-printing.h` declares reusable fixtures for source-printing selftests. The fixtures create temporary source files, install a temporary line table, and provide a file cache so source-annotation tests can run against real file-backed inputs.

## Important APIs/Data Structures
- `diagnostics::selftest::source_printing_fixture`: RAII test fixture with temporary file content, line-table override, and `file_cache`.
- `get_filename()`: exposes the generated temporary file path to tests.
- Members: `m_content`, `m_tmp_source_file`, `m_ltt`, and `m_fc`.
- `source_printing_fixture_one_liner_utf8`: specialized fixture for one-line UTF-8 source-printing tests involving multibyte and multi-column characters.

## Control Flow
- The constructor API indicates setup is automatic on fixture creation and cleanup is automatic on destruction.
- The comments define the intended byte-column vs display-column geometry for the UTF-8 one-liner fixture, which downstream tests can use to assert caret/range alignment.
- Implementations are not present in this subset, so the concrete setup/teardown sequence is external to the listed files.

## Dependencies
- Includes `selftest.h` and `diagnostics/file-cache.h`.
- Depends on `temp_source_file`, `line_table_case`, and `line_table_test` from the selftest infrastructure.

## Integration Points
- Intended to pair with `selftest-context.h/.cc` and source-printing policy code so tests can exercise real file lookup and line-map behavior.
- The fixture directly supports validation of display-column handling, which also matters for SARIF region column calculations elsewhere in this subset.

## Risks
- Because implementations are outside the listed files, this subset cannot verify cleanup robustness or exact line-table manipulation.
- UTF-8 tests are sensitive to display-width policy; changes in width computation or source decoding can invalidate assumptions documented here.
- Temporary-file and global `line_table` manipulation can create hidden coupling across tests if fixture lifetimes overlap incorrectly.

## Test/Build Signals
- Entire header is guarded by `CHECKING_P`, marking it as non-production support code.
- The detailed column-layout comment is itself a strong test oracle for expected source-printing behavior.
