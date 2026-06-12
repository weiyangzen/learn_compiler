# Research: sources/gcc/gcc/rust/parse/rust-cfg-parser.h

## Purpose
`rust-cfg-parser.h` declares the public interface for parsing `-frust-cfg` option payloads and documents the accepted mini-grammar.

## Important APIs/Data Structures
- `bool parse_cfg_option(std::string &input, std::string &key, std::string &value);` is the sole production API.
- The header comment documents the accepted grammar as `identifier` or `identifier '=' '"' identifier '"'`.
- Under `#if CHECKING_P`, it declares `selftest::rust_cfg_parser_test()`.

## Control Flow
- There is no executable logic here; the header's main control-flow contribution is the documented contract:
- callers provide raw user input;
- the implementation returns `true` on valid input;
- `key` always receives the parsed identifier;
- `value` receives the parsed string payload if present.

## Dependencies
- Includes `rust-system.h`.
- Uses `std::string` through the transitive system header.

## Integration Points
- This header exposes cfg-option parsing to whichever frontend or driver component handles `-frust-cfg`.
- It also registers a selftest entry point for GCC checking builds.

## Risks
- The documented grammar is slightly simplified compared with the implementation, which actually delegates the value side to literal-expression parsing and then filters to string literals.
- Because the API takes non-const `input`, callers may assume mutation even though the implementation only reads it.
- The header itself carries no error-reporting channel beyond `bool`, so richer diagnostics must happen outside this interface if needed.

## Test/Build Signals
- The selftest declaration is the local validation hook.
- Build success is straightforward: this header must stay synchronized with the `.cc` signature and any users of the selftest symbol.
