# Changelog

## [1.0.0] - 2026-09-20

### Added

- Standardized the initial Gitea development package and public GitHub export boundary.
- Set the plugin manifest version to `1.0.0`.

## Unreleased

### Added

- Marketplace-compatible self-contained plugin using the bundled Nameplate bridge.
- Omarchy bar plugin with hide/show controls and a 3×3 placement grid.
- Configurable overlay scale slider (75%–160%) with larger, inset defaults.
- Channel-name display in the click-through overlay.
- Installer, removal, manual diagnostics, token-handling, and Gamescope notes.

### Security

- Verify the local Discord RPC listener before sending the OAuth token.
- Bound RPC, token-exchange, channel, and roster data.
- Harden token storage against symlink and permission attacks.
- Restrict avatar fetching to bounded Discord CDN PNGs and use initials as a fallback.
