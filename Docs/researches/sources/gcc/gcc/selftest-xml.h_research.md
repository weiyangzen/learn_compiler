# Research: sources/gcc/gcc/selftest-xml.h

## Purpose
This header adds XML-specific assertions to GCC's selftest framework so tests can compare serialized XML trees against exact expected source text.

## Important APIs/data structures
- `assert_xml_print_eq(const location &, const xml::node &, const char *)`: renders an XML node with indentation and compares it to expected text.
- `ASSERT_XML_PRINT_EQ(XML_NODE, EXPECTED_VALUE)`: macro wrapper that captures `SELFTEST_LOCATION`.
- Depends on `xml::node` from `xml.h`.

## Control flow
- Tests build an `xml::node` graph, invoke `ASSERT_XML_PRINT_EQ`, and rely on common selftest failure machinery if the rendered output diverges.
- Serialization details are abstracted behind the helper, keeping call sites compact.

## Dependencies
- Includes `xml.h` directly for XML node types.
- Uses `selftest::location` and `SELFTEST_LOCATION` semantics from the generic selftest framework.
- Guarded by `CHECKING_P`.

## Integration points
- Supports XML printer/parser selftests and any subsystem that emits XML diagnostics or reports.
- Connects the generic assertion system to GCC's XML serialization layer.

## Risks
- Exact-string comparisons make tests vulnerable to benign formatting or indentation changes.
- Because expected strings are source literals, large XML outputs can become hard to maintain.

## Test/build signals
- Available only in checking builds.
- Most useful in suites like `xml_cc_tests` that validate textual round-tripping or pretty-print stability.
