# Research: sources/cmake/Source/CursesDialog/form/fty_ipv4.c

## Purpose
`fty_ipv4.c` provides a simple IPv4 address field type. It validates dotted-quad syntax and admits only digits and periods during per-character entry.

## Important APIs/Data Structures
- Validation callbacks: `Check_IPV4_Field`, `Check_IPV4_Character`.
- Exported type pointer: `TYPE_IPV4`.
- Unlike most other types here, it has no argument payload and no custom allocation/copy/free callbacks.

## Control Flow
- `Check_IPV4_Field` reads the display buffer, requires the first character to be a digit, parses four unsigned integers with `sscanf("%u.%u.%u.%u%n", ...)`, skips trailing whitespace, and accepts only if all four octets were present and each is `<= 255`.
- `Check_IPV4_Character` allows only digits and `.`.
- The static `typeIPV4` advertises only validation callbacks plus `_RESIDENT`.

## Dependencies
- Includes `form.priv.h`.
- Uses `field_buffer`, `isdigit`, `isspace`, and `sscanf`.

## Integration Points
- Plugged into the generic `FIELDTYPE` validation flow in `frm_driver.c`.
- Suitable for fields that want syntax validation without canonical rewriting.

## Risks
- There is no normalization step, so alternative textual forms such as leading-zero octets remain unchanged if accepted.
- The parser is syntax-only; it does not reject values like `001.002.003.004` or apply stricter networking conventions.

## Test/Build Signals
- Runtime checks should cover octet bounds, missing segments, trailing junk, trailing spaces, and character-level rejection of non-digit separators.
