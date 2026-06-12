# Research: sources/automake/contrib/checklinkx

## Purpose
This is a large Perl-based W3C link checker fork used by Automake to validate the generated HTML manual and related documentation assets, both interactively and recursively.

## Important APIs/data structures
- Two packages define the main APIs: `W3C::UserAgent` wraps `LWP::RobotUA`/`LWP::UserAgent`, while `W3C::LinkChecker` subclasses `HTML::Parser`.
- Global state is stored in `%Opts`, `%Cfg`, `%processed`, `%results`, `%redirects`, `$ua`, `$Accept`, `$ContentTypes`, `$CssUrl`, and `$doc_count`.
- Major subroutines include `parse_arguments`, `urize`, `check_uri`, `get_document`, `get_uri`, `record_results`, `record_redirects`, `parse_document`, `check_validity`, `links_summary`, `anchors_summary`, `html_header`, and `html_footer`.
- Parser-facing data structures track per-document `Anchors` and `Links`, plus per-link fragment maps and result records.

## Control flow
Startup sanitizes the environment, loads optional configuration, initializes user-agent behavior and command-line defaults, then branches between command-line mode and CGI mode. In command-line mode it parses options, normalizes URIs, and calls `check_uri` per starting URI. `check_uri` fetches the document through `get_document`, defines recursion scope, parses HTML or CSS via `parse_document`, builds canonical link and fragment maps, validates targets through `check_validity`, summarizes broken links and anchors, and optionally recurses into reachable in-scope documents. Internally, `get_uri` performs HTTP requests with auth, referer, timeout, redirect, and cookie handling; `record_results` and `record_redirects` normalize the outcomes; the parser methods `start`, `end`, `text`, `declaration`, `parse_css`, and `parse_style` extract links and anchors from markup and CSS. The file ends with HTML and plain-text reporting paths.

## Dependencies
- Heavy CPAN stack: LWP, Net::HTTP, CSS::DOM, HTML::Parser, HTTP::* classes, URI modules, Time::HiRes, and optional CGI, Config::General, Term::ReadKey, Locale modules, cookies, and Net::IP/Net::hostent.
- Reads optional config from `/etc/w3c/checklink.conf` or `W3C_CHECKLINK_CFG`.
- Used by Automake's documentation build via `doc/local.mk` `checklinkx`-style targets, as noted in the file comment.

## Integration points
For Automake this script is not part of the core generator; it is a maintainer-quality gate for the HTML manual. It consumes the built documentation tree, can write HTML reports, supports exclusion lists for incremental checking, and honors recursive traversal and fragment validation needed for generated manuals.

## Risks
- The script is large, globally stateful, and mixes UI, network, parsing, and reporting concerns, making local changes easy to regress.
- Network-dependent checks are inherently flaky: DNS failures, auth, robots.txt, transient redirects, and non-public IP protections all affect outcomes.
- Recursive checking and global caches can grow large on broad document trees; mis-scoped recursion or exclusion regexes will drastically change runtime and result volume.

## Test/build signals
- The script itself exposes rich runtime signals: summary counts, per-link statuses, redirect histories, and explicit failure codes for robots.txt, DNS, and disallowed IP/protocol checks.
- For Automake the meaningful build signal is successful documentation link validation against generated HTML without unexpected broken links, fragment errors, or redirect noise.
