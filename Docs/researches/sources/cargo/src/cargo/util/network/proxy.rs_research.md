# Research: sources/cargo/src/cargo/util/network/proxy.rs

## Purpose
This module resolves whether Cargo should use an HTTP proxy and where that proxy setting should come from.

## Important APIs/Data Structures
- `http_proxy(http: &CargoHttpConfig) -> Option<String>` resolves an explicit proxy value.
- `http_proxy_exists(http, gctx) -> bool` checks config and environment for any proxy indication.
- `LIBCURL_HTTP_PROXY_ENVS` lists the environment variables libcurl may use directly.

## Control Flow
- `http_proxy` prefers Cargo's `http.proxy` config and falls back to Git's global `http.proxy` setting via `git2::Config::open_default`.
- `http_proxy_exists` first checks `http_proxy(...)`, then checks the standard proxy-related environment variables via `GlobalContext`.

## Dependencies
- Uses `CargoHttpConfig`, `GlobalContext`, and `git2`.

## Integration Points
- `network/http.rs` uses this module both to populate `HandleConfiguration.proxy` and to decide if the custom transport layer is needed at all.

## Risks
- Environment variables are only checked for existence, not validity.
- Git config lookup can fail silently by design because the function returns `Option`.

## Test/Build Signals
This file has no local tests. Its correctness is primarily exercised indirectly through HTTP transport setup.
