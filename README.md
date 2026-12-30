# mcp-zenskar (deprecated)

> **⚠️ This package is deprecated and no longer maintained.**
> Zenskar MCP is now a hosted server. Connect to it by URL, with nothing to install:
>
> **`https://mcp.zenskar.com/mcp`**

Versions already installed are not being removed from npm, but this package will not get new tools, fixes or security updates.

## Switch to the hosted server

1. Remove the old `zenskar` entry (the one that runs `npx mcp-zenskar` or `mcp-zenskar`) from your MCP client's config.
2. Add the hosted server using the steps for your client below.
3. Sign in to Zenskar when your client asks you to.

### Claude (web and desktop)

Open **Settings → Connectors**, add a custom connector, and enter `https://mcp.zenskar.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http zenskar https://mcp.zenskar.com/mcp
```

Then run `/mcp` in Claude Code to sign in.

### Other MCP clients

Add a remote (Streamable HTTP) server with the URL `https://mcp.zenskar.com/mcp`.

If you installed the old package globally, remove it:

```bash
npm uninstall -g mcp-zenskar
```

## Help

See the [Zenskar documentation](https://docs.zenskar.com) or contact your Zenskar team.

## License

MIT
