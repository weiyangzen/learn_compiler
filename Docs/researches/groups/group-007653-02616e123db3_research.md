## `sources/systemtap/nss-server-info.cxx`
Purpose: implements compile-server discovery, selection, trust management, and cacheing for the SystemTap client when `HAVE_NSS` is enabled; optionally augments discovery with Avahi (`HAVE_AVAHI`) and supports HTTP-backed server handling via the selected `client_backend`.

Important symbols/configuration:
- `compile_server_info`: carries `host_name`, `unresolved_host_name`, `PRNetAddr address`, `port`, `fully_specified`, `version`, `sysinfo`, `certinfo`, `mok_fingerprints`. Methods define emptiness/completeness, host rendering, equality, and version-based ordering.
- `compile_server_cache`: per-session cache of `default/specifed/trusted/signing/online/all` server lists plus DNS resolution cache.
- Query mask enum `compile_server_properties` and helpers `default_server_spec()`, `server_spec_to_pmask()`, `get_server_info()`.
- Trust APIs: `nss_client_manage_server_trust()`, `add_server_trust()`, `revoke_server_trust()`, `get_server_info_from_db()`, `nss_trustNewServer()`.
- Discovery/filter APIs: `nss_get_specified_server_info()`, `nss_get_all_server_info()`, `nss_get_or_keep_*()` variants, `nss_add_server_info()`, `nss_keep_common_server_info()`, `nss_keep_server_info_with_cert_and_port()`.
- Parsing/resolution helpers: `isIPv6()`, `isIPv4()`, `isCertSerialNumber()`, `isDomain()`, `resolve_host()`.

Dependencies:
- Internal headers: `session.h`, `cscommon.h`, `csclient.h`, `client-nss.h`, `staputil.h`, `stap-probe.h`, `nsscommon.h`.
- NSS/NSPR: certificate DB access, networking address types, SSL policy, error reporting.
- Avahi: LAN discovery of `_stap._tcp` services and TXT records (`sysinfo`, `certinfo`, `version`, `mok_info`).
- libc/networking: `getaddrinfo`, `getnameinfo`, `glob`, `chmod`, socket structs.

Integration role:
- Converts user-facing options such as `--use-server`, `--trust-servers`, and status queries into concrete server records.
- Merges information from three sources: explicit specs, Avahi online discovery, and NSS certificate databases.
- Applies compatibility filtering against `systemtap_session` fields like `kernel_release`, `architecture`, `privilege`, `mok_fingerprints`, and backend choice.
- Maintains deduplicated, progressively enriched server records across the session.

Risks:
- Global NSS lifecycle is delicate; repeated init/shutdown paths and mixed read-only/read-write modes are easy to misuse.
- `nssInitContext()` flag handling in `nsscommon.cxx` affects callers here; read/write semantics should be checked end to end.
- Equality/merge logic intentionally tolerates partial records; useful for discovery, but duplicate collapse may hide conflicting data.
- Avahi timeout is fixed at 0.5s, so discovery may miss slow responders.
- Link-local IPv6 scope handling is fragile; code preserves `scope_id`, but incomplete input still causes connection failures.
- Some parser logic is permissive, especially `isDomain()` and cert-serial parsing, so malformed inputs may classify unexpectedly.

Study notes:
- The most important control flow is: parse server spec -> resolve/augment -> merge with known servers -> filter by trust/online/compatible/signing.
- `fully_specified` mainly means “safe to contact directly” rather than “all metadata known”.
- Online discovery and trust DB lookup are cached in `systemtap_session::server_cache`; repeated queries are intended to be cheap.
- Version preference is descending via `compile_server_info::operator<`, using `cs_protocol_version`.

## `sources/systemtap/nss-server-info.h`
Purpose: public declaration surface for compile-server discovery/trust functionality under `HAVE_NSS`.

Important symbols/configuration:
- Exit/error codes: `NSS_SUCCESS`, `NSS_GENERAL_ERROR`, `NSS_CA_CERT_INVALID_ERROR`, `NSS_SERVER_CERT_EXPIRED_ERROR`.
- `compile_server_info` struct declaration mirrors the implementation and exposes comparison/query helpers.
- Exposes trust/status entry points: `nss_client_query_server_status()`, `nss_client_manage_server_trust()`, `nss_trustNewServer()`.
- Exposes server list acquisition/filter/merge APIs and DB helpers like `global_client_cert_db_path()`, `signing_cert_db_path()`, `get_server_info_from_db()`.

Dependencies:
- Pulls in `session.h`, `csclient.h`, `cscommon.h`; depends on NSS types such as `SECStatus`, `CERTCertificate`, `PRNetAddr`.

Integration role:
- Serves as the interface between command/session code and the NSS-aware server discovery implementation.
- Encodes the main data model (`compile_server_info`) shared across discovery, trust management, and backend connection code.

Risks:
- Header exposes many low-level list-manipulation functions, so callers can easily depend on merge/filter subtleties.
- API is conditionally compiled away with `HAVE_NSS`; callers must be guarded consistently.

Study notes:
- This is the minimal map of the feature area: start with `compile_server_info`, then the `nss_get_*` and `nss_keep_*` families to understand data flow.

## `sources/systemtap/nsscommon.cxx`
Purpose: shared NSS/NSPR support code for SystemTap certificate databases, logging, certificate generation/validation, trust import, file signing, and optional PEM/OpenSSL interop.

Important symbols/configuration:
- Path helpers: `server_cert_db_path()`, `local_client_cert_db_path()`, `add_cert_db_prefix()`. Prefix logic depends on NSS version and chooses `sql:` or `dbm:`.
- NSS lifecycle: `nssInitContext()`, `nssInit()`, `nssCleanup()`, `nssError()`, `nssPasswordCallback()`.
- Logging: `start_log()`, `log_ok()`, `log()`, `end_log()`.
- DB maintenance: `clean_cert_db()`, permission checks, `check_cert()`, `gen_cert_db()`.
- Certificate/key generation pipeline: `init_password()`, `generate_private_key()` (RSA 4096), `generate_cert_request()`, `create_cert()`, `sign_cert()`, `add_server_cert()`.
- Client trust import: `add_client_cert()`.
- Cert lookup/validation: `get_cert_list_from_db()`, `get_host_name()`, `cert_db_is_valid()`, `cert_is_valid()`.
- File signing: `sign_file()`.
- Utility: `PR_Read_Complete()`, `read_cert_info_from_file()`.
- `HAVE_HTTP_SUPPORT` block adds NSS-to-PEM conversion and SAN matching via OpenSSL.

Dependencies:
- NSS/NSPR/SSL/CERT/PK11 APIs dominate the file.
- `staputil.h` supplies filesystem helpers and home-directory lookup.
- Optional OpenSSL is only used for PEM conversion/SAN inspection for HTTP support.

Integration role:
- This is the cryptographic substrate beneath `nss-server-info.cxx` and likely server-side certificate management code.
- Provides both operational primitives (initialize NSS, add a cert, sign a file) and policy decisions (default DB paths, certificate nicknames, acceptable cert usages).
- Bridges NSS DB state with filesystem layout and SystemTap-specific certificate conventions.

Risks:
- `nssInitContext()` sets `PRUint32 flags = (readWrite ? NSS_INIT_READONLY : 0) ...`; that looks inverted relative to the parameter name and deserves verification.
- There is debug logging to `/tmp/nssinit.log` inside `nssInitContext()`, which is unexpected in production code and may leak environment/path information.
- Permission checks target legacy DB filenames `cert8.db`, `key3.db`, `secmod.db`, while newer NSS SQL DBs use different filenames; this may age badly with `sql:` prefixed DBs.
- NSS shutdown is global/forceful; mixed callers must coordinate carefully.
- Certificate generation hardcodes RSA 4096 and specific trust strings; any protocol/crypto policy change must update multiple call sites.
- Manual memory ownership is dense: arenas, CERT objects, slots, and SECItems are managed through many error branches.

Study notes:
- The key mental model is “SystemTap stores its own NSS DBs and self-manages both server and client trust”.
- `server_cert_nickname()` returning `"stap-server"` is a central convention reused across DB lookup/import.
- `create_cert()` adds SAN DNS names and NSS cert-type extensions for SSL server and object signing, which explains why the same cert participates in both transport trust and module-signing workflows.
- `read_cert_info_from_file()` computes a SHA-256 fingerprint from DER bytes, not the legacy NSS serial format used elsewhere; do not conflate those identifiers.

## `sources/systemtap/nsscommon.h`
Purpose: mixed C/C++ header for the shared NSS support layer, exposing both pure C linkage utilities and higher-level C++ helpers.

Important symbols/configuration:
- `INIT(v,i)` macro supports defaulted parameters in C++ while remaining C-compatible.
- Internationalization macros `_`, `_N`, `_F`, `_NF`.
- C-linkage API: `nssPasswordCallback`, `nssInit`, `nssInitContext`, `nssCleanup`, `nsscommon_error`, `nssError`, `PR_Read_Complete`.
- C++ API: DB path helpers, logging, hostname extraction, optional HTTP PEM helpers, certificate DB generation/validation, `add_client_cert`, `sign_file`, `get_cert_list_from_db`, `read_cert_info_from_file`.
- `db_init_types` controls whether `add_client_cert()` initializes NSS itself, uses `NSS_InitContext`, or assumes NSS is already initialized.

Dependencies:
- Includes NSS headers (`pk11func.h`, `nss.h`), `config.h`, and optionally `libintl.h`/`locale.h`.

Integration role:
- Defines the stable interface consumed by both client/server code and any C compilation units needing NSS helpers.
- Centralizes localization and default-argument compatibility mechanics for the NSS subsystem.

Risks:
- The header exposes global-init/shutdown functions directly; incorrect call ordering by consumers can destabilize the whole NSS process state.
- Conditional APIs behind `HAVE_HTTP_SUPPORT` and C++ guards mean build configuration materially changes the available surface.

Study notes:
- Read this header as the index for the NSS subsystem: lifecycle, trust import, cert generation, file signing, and HTTP interop are the main capabilities.
