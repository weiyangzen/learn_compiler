# Research: sources/cmake/Utilities/cmcurl/lib/noproxy.c

## Purpose
Implements no-proxy matching logic. Given a host or IP address and a `no_proxy` string, it decides whether curl should bypass the configured proxy for that target.

## Important APIs/Data Structures
- `cidr4_match()` and `cidr6_match()`: helper matchers for IPv4/IPv6 CIDR rules.
- `enum nametype`: classifies the input name as hostname, IPv4, or IPv6.
- `match_host()`: compares hostname tokens with exact-match and domain-suffix semantics.
- `match_ip()`: parses optional CIDR suffixes and delegates to the appropriate IP matcher.
- `Curl_check_noproxy()`: public decision function exported through `noproxy.h`.

## Control Flow
- `Curl_check_noproxy()` first rejects empty names and short-circuits `no_proxy == "*"`.
- It detects whether the input `name` parses as IPv4 or IPv6; otherwise it treats it as a hostname and normalizes trailing dots away for matching.
- It tokenizes the comma-separated `no_proxy` list while skipping blanks.
- Each token is matched as either a hostname/domain suffix or an IP/CIDR rule. The function returns `TRUE` on the first match and `FALSE` only after all tokens fail.
- `match_ip()` splits `token/bits`, validates the numeric prefix length with `curlx_str_number()`, and then applies `cidr4_match()` or `cidr6_match()`.

## Dependencies
- Uses `curlx_inet_pton` for IP parsing and `curlx/strparse.h` for token and number parsing.
- IPv6 behavior is conditional on `USE_IPV6`; when disabled, `cidr6_match()` is compiled as a stub returning `FALSE`.
- Depends on system networking headers for address constants and byte-order helpers.

## Integration Points
- Higher-level proxy selection code calls `Curl_check_noproxy()` to decide whether proxy settings should be bypassed for a target name.
- The matcher supports both hostnames and literal addresses, so callers do not need separate code paths for DNS names and direct IP URLs.

## Risks
- Matching semantics are intentionally suffix-based for hostnames; callers expecting shell-style wildcards will not get them.
- CIDR parsing rejects malformed bit counts, but overly large prefixes only fail inside the lower-level match helpers, so behavior depends on both parser and matcher validation paths.
- Trailing-dot normalization is asymmetric and deliberate; future changes need to preserve the exact domain-match rules documented in `match_host()`.

## Test/Build Signals
- Entire file is excluded under `CURL_DISABLE_PROXY`.
- `cidr4_match()` and `cidr6_match()` are marked `@unittest 1614`, giving this file explicit unit-test hooks.
- IPv6 support and behavior change with `USE_IPV6`, which is a key build-time signal for coverage expectations.
